This page builds a small console program with a logging aspect. You need a .NET SDK, nothing else.

## 1. Create a project and add the package

```
dotnet new console -n AspectDemo
cd AspectDemo
dotnet add package MethodBoundaryAspect.Fody
```

The package brings Fody along, the tool that changes the assembly during the build.

## 2. Switch the weaver on

Create the file `FodyWeavers.xml` next to the project file:

```xml
<Weavers>
  <MethodBoundaryAspect />
</Weavers>
```

Every project with aspects on its methods needs this file.

## 3. Write an aspect

Create the file `LogAttribute.cs`:

```csharp
using System;
using MethodBoundaryAspect.Fody.Attributes;

public sealed class LogAttribute : OnMethodBoundaryAspect
{
    // before the method
    public override void OnEntry(MethodExecutionArgs args)
    {
        var values = string.Join(", ", args.Arguments);
        Console.WriteLine($"{args.Method.Name}({values})");
    }

    // after the method
    public override void OnExit(MethodExecutionArgs args)
    {
        Console.WriteLine($"  returned {args.ReturnValue}");
    }

    // when the method throws
    public override void OnException(MethodExecutionArgs args)
    {
        Console.WriteLine($"  failed: {args.Exception.Message}");
    }
}
```

Only override the methods you need.

## 4. Use it

Replace the content of `Program.cs`:

```csharp
using System;

var calculator = new Calculator();
calculator.Add(1, 2);

try
{
    calculator.Divide(1, 0);
}
catch (DivideByZeroException)
{
    Console.WriteLine("caught by the program");
}

public class Calculator
{
    [Log]
    public int Add(int a, int b) => a + b;

    [Log]
    public int Divide(int a, int b) => a / b;
}
```

## 5. Run it

```
dotnet run
```

```
Add(1, 2)
  returned 3
Divide(1, 0)
  failed: Attempted to divide by zero.
caught by the program
```

The exception still reaches the program: an aspect sees it, but does not stop it unless you [tell it to](Recipes#swallowing-exceptions).

## Use it on many methods

Put the attribute on a class to log all of its methods:

```csharp
[Log]
public class Calculator
```

Or on the whole project, in any file below the `using` lines:

```csharp
[assembly: Log]
```

`[DisableWeaving]` leaves a method or class out. Names and visibilities can be filtered as well, see [Applying aspects](https://github.com/vescon/MethodBoundaryAspect.Fody#applying-aspects).

## Three things that surprise beginners

1. **After an exception `OnExit` is not called,** only `OnException`. Code that always has to run goes into both.
2. **An `async` method calls `OnExit` when it returns its task,** usually before the work is done. See [the recipe](Recipes#running-code-when-an-async-method-is-done).
3. **Aspects are not inherited.** An aspect on a base class or an interface does not apply to the derived class.

## Next

- Copy an aspect from the [recipes](Recipes)
- Look something up in the [FAQ](FAQ)
- Open a [complete sample project](https://github.com/vescon/MethodBoundaryAspect.Fody/tree/master/Samples)
