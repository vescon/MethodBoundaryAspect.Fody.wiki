Aspects to copy. Each one can be used as it is, with `using MethodBoundaryAspect.Fody.Attributes;` at the top of the file. New here? Begin with [Getting started](Getting-started).

- [Logging calls](#logging-calls)
- [Measuring the time](#measuring-the-time)
- [Caching](#caching)
- [Transactions](#transactions)
- [Checking arguments](#checking-arguments)
- [Wrapping exceptions](#wrapping-exceptions)
- [Swallowing exceptions](#swallowing-exceptions)
- [Using a logger or other services](#using-a-logger-or-other-services)
- [Running code when an async method is done](#running-code-when-an-async-method-is-done)

## Logging calls

Writes the name and value of every argument:

```csharp
using System;
using System.Linq;

public sealed class LogCallAttribute : OnMethodBoundaryAspect
{
    public override void OnEntry(MethodExecutionArgs args)
    {
        var values = args.Method.GetParameters()
            .Zip(args.Arguments, (p, value) => $"{p.Name}={value}");

        Console.WriteLine(
            $"{args.Method.Name}({string.Join(", ", values)})");
    }
}

public class Shop
{
    [LogCall]
    public void Order(string article, int count) { }
}

// Order("pen", 3) writes: Order(article=pen, count=3)
```

Careful: this also writes passwords and personal data. Leave such methods out with `[DisableWeaving]`.

## Measuring the time

For normal and `async` methods. The stopwatch is kept in `args.MethodExecutionTag`, which belongs to one call. Don't use a field of the aspect for that: calls can share the aspect.

```csharp
using System;
using System.Diagnostics;
using System.Threading.Tasks;

public sealed class MeasureAttribute : OnMethodBoundaryAspect
{
    public override void OnEntry(MethodExecutionArgs args)
    {
        args.MethodExecutionTag = Stopwatch.StartNew();
    }

    public override void OnExit(MethodExecutionArgs args)
    {
        var name = args.Method.Name;
        var watch = (Stopwatch)args.MethodExecutionTag;

        // async: wait until the work is done
        if (args.ReturnValue is Task task)
            task.ContinueWith(_ => Write(name, watch),
                TaskContinuationOptions.ExecuteSynchronously);
        else
            Write(name, watch);
    }

    private static void Write(string name, Stopwatch watch) =>
        Console.WriteLine($"{name}: {watch.ElapsedMilliseconds} ms");
}
```

A normal method that throws is not measured. Override `OnException` as well if you need that. A `ValueTask` is not a `Task`, see [the documentation](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/docs/async-methods.md#valuetask).

## Caching

Returns the stored value and skips the method:

```csharp
using System.Collections.Concurrent;

public sealed class CacheAttribute : OnMethodBoundaryAspect
{
    private static readonly ConcurrentDictionary<object, object>
        Values = new ConcurrentDictionary<object, object>();

    public override void OnEntry(MethodExecutionArgs args)
    {
        // without method and object in the key,
        // other methods would get this value as well
        var key = (args.Method, args.Instance, args.Arguments[0]);
        args.MethodExecutionTag = key;

        if (Values.TryGetValue(key, out var value))
        {
            args.ReturnValue = value;
            args.FlowBehavior = FlowBehavior.Return;
        }
    }

    public override void OnExit(MethodExecutionArgs args)
    {
        Values[args.MethodExecutionTag] = args.ReturnValue;
    }
}

public class Customers
{
    public int Loads;

    // runs once per object and id
    [Cache]
    public string LoadName(int id)
    {
        Loads++;
        return "Customer " + id;
    }
}
```

- Only for normal (not `async`), not generic methods with **one** parameter.
- It shows the principle: nothing is ever removed, so the cache keeps growing. For real use take a cache with a time limit.

## Transactions

Commits when the method succeeds and rolls back when it throws:

```csharp
using System.Transactions;

public sealed class InTransactionAttribute : OnMethodBoundaryAspect
{
    public override void OnEntry(MethodExecutionArgs args)
    {
        args.MethodExecutionTag = new TransactionScope();
    }

    public override void OnExit(MethodExecutionArgs args)
    {
        var scope = (TransactionScope)args.MethodExecutionTag;
        scope.Complete();
        scope.Dispose();
    }

    public override void OnException(MethodExecutionArgs args)
    {
        var scope = (TransactionScope)args.MethodExecutionTag;
        scope.Dispose();
    }
}
```

**Not for `async` methods:** `OnExit` would commit before the work is done. Create the `TransactionScope` inside such a method, with `TransactionScopeAsyncFlowOption.Enabled`.

With several aspects on the method: if a later one throws in its `OnEntry`, the scope stays open. Let the transaction run last with [`[AspectOrderIndex]`](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/docs/applying-aspects.md#several-aspects-on-one-method).

## Checking arguments

An exception in `OnEntry` reaches the caller, the method does not run:

```csharp
using System;

public sealed class NotNullAttribute : OnMethodBoundaryAspect
{
    public override void OnEntry(MethodExecutionArgs args)
    {
        var parameters = args.Method.GetParameters();
        for (var i = 0; i < parameters.Length; i++)
        {
            if (args.Arguments[i] == null)
                throw new ArgumentNullException(parameters[i].Name);
        }
    }
}

public class Mailer
{
    [NotNull]
    public void Send(string to, string text) { }
}

// Send("me", null) throws an ArgumentNullException for "text"
```

`Span<T>` and pointers are always `null` in `args.Arguments`, and `out` parameters usually are: don't use it for such methods.

## Wrapping exceptions

Throw a new exception in `OnException` and keep the original one as inner exception:

```csharp
using System;

public class StorageException : Exception
{
    public StorageException(string message, Exception inner)
        : base(message, inner) { }
}

public sealed class WrapErrorsAttribute : OnMethodBoundaryAspect
{
    public override void OnException(MethodExecutionArgs args)
    {
        throw new StorageException(
            args.Method.Name + " failed", args.Exception);
    }
}

public class Storage
{
    [WrapErrors]
    public void Save() => throw new TimeoutException();
}

// Save() throws a StorageException
```

This also works for `async` methods.

## Swallowing exceptions

`FlowBehavior.Continue` stops the exception, the method returns `args.ReturnValue`:

```csharp
using System;

public sealed class FallbackAttribute : OnMethodBoundaryAspect
{
    public object Value { get; set; }

    public override void OnException(MethodExecutionArgs args)
    {
        Console.WriteLine("ignored: " + args.Exception.Message);
        args.ReturnValue = Value;
        args.FlowBehavior = FlowBehavior.Continue;
    }
}

public class Settings
{
    [Fallback(Value = 10)]
    public int ReadSize(string text) => int.Parse(text);
}

// ReadSize("abc") returns 10
```

The type of `Value` has to match the return type of the method. For an `async Task<int>` method it is an `int` as well, not a task. Always log what you swallow, otherwise errors are hard to find.

## Using a logger or other services

An aspect is an attribute, so a dependency injection container cannot pass anything to its constructor. There are two ways to get a service.

### From the object the method is called on

The object got the logger from the container, the aspect takes it from there. This also works for scoped services:

```csharp
using Microsoft.Extensions.Logging;

public interface IHasLogger
{
    ILogger Logger { get; }
}

public sealed class LogErrorsAttribute : OnMethodBoundaryAspect
{
    public override void OnException(MethodExecutionArgs args)
    {
        if (args.Instance is IHasLogger source)
            source.Logger.LogError(args.Exception,
                "{Method} failed", args.Method.Name);
    }
}

public class OrderService : IHasLogger
{
    public OrderService(ILogger<OrderService> logger) =>
        Logger = logger;

    public ILogger Logger { get; }

    [LogErrors]
    public void PlaceOrder() =>
        throw new System.InvalidOperationException("no stock");
}
```

### From a static property

Set it once when the application starts. This also works for static methods, but only for singletons:

```csharp
using Microsoft.Extensions.Logging;

public sealed class TraceAttribute : OnMethodBoundaryAspect
{
    public static ILoggerFactory LoggerFactory { get; set; }

    public override void OnEntry(MethodExecutionArgs args)
    {
        // null until the application has set it
        LoggerFactory?
            .CreateLogger(args.Method.DeclaringType.FullName)
            .LogInformation("{Method}", args.Method.Name);
    }
}
```

With a host, set it between `Build()` and `Run()`:

```
TraceAttribute.LoggerFactory =
    app.Services.GetRequiredService<ILoggerFactory>();
```

A complete project is in [Samples/LoggingAsync_NetCore](https://github.com/vescon/MethodBoundaryAspect.Fody/tree/master/Samples/LoggingAsync_NetCore).

## Running code when an async method is done

An `async` method calls `OnExit` when it returns its task. Continue that task to run code after the work:

```csharp
using System;
using System.Threading.Tasks;

public sealed class NotifyWhenDoneAttribute : OnMethodBoundaryAspect
{
    public override void OnExit(MethodExecutionArgs args)
    {
        var name = args.Method.Name;
        if (args.ReturnValue is Task task)
            task.ContinueWith(
                t => Console.WriteLine($"{name}: {t.Status}"),
                TaskContinuationOptions.ExecuteSynchronously);
    }
}

public class Loader
{
    [NotifyWhenDone]
    public async Task<int> LoadAsync()
    {
        await Task.Delay(50);
        return 42;
    }
}

// writes "LoadAsync: RanToCompletion" after the delay
```

- `t.Status` is `Faulted` or `Canceled` if the work did not succeed.
- The caller may continue at the same time as your code. If it has to wait for your code, replace `args.ReturnValue`, see [the documentation](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/docs/async-methods.md#running-code-when-the-work-has-finished). There is also the variant for `ValueTask`.
