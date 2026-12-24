## My aspect is not called

Check these in order:

1. **`FodyWeavers.xml`** is in the project that contains the *method* (not only in the one with the aspect) and has the entry `<MethodBoundaryAspect />`.
2. **That project references the package** `MethodBoundaryAspect.Fody` itself.
3. **The project was really rebuilt.** Use `dotnet build --no-incremental`.
4. **The build output** has a warning that names the method, see [build warnings](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/docs/build-warnings.md).
5. **The method can be woven.** Constructors, abstract methods, lambdas and local functions cannot, see [what is not woven](https://github.com/vescon/MethodBoundaryAspect.Fody#methods-classes-properties-and-assemblies).
6. **The aspect is on this method.** Aspects on a base class, a virtual method or an interface are not inherited.

## Why is `OnExit` not called?

The method threw an exception. Then only `OnException` is called.

## Why is `OnExit` of my async method called too early?

It is called when the method returns its task. See [Running code when an async method is done](Recipes#running-code-when-an-async-method-is-done).

## My aspect runs twice

It is applied twice, for example on the class and on the method. Every application counts.

## Properties are logged as well, how do I stop that?

An aspect on a class or assembly also hits property getters and setters. Put `[AspectSkipProperties(true)]` on your aspect class.

## Can an aspect run the method again (retry)?

No. An aspect can skip a method or replace its result, but not call it again. Use a library such as [Polly](https://github.com/App-vNext/Polly) for retries.

## Can I use dependency injection in an aspect?

Not in its constructor, but there are two other ways, see [Using a logger or other services](Recipes#using-a-logger-or-other-services).

## In which order do several aspects run?

`OnEntry`: assembly, class, method, and on the same level from top to bottom. `OnExit` and `OnException` in the opposite order. `[AspectOrderIndex]` changes it, see [Several aspects on one method](https://github.com/vescon/MethodBoundaryAspect.Fody#several-aspects-on-one-method).

## What is `$_executor_...` in my stack trace?

The original body of your method. The weaver moves it there and calls it between `OnEntry` and `OnExit`.

## Does it make my program slow?

Hardly: a simple aspect costs a few nanoseconds per call. What your aspect does usually costs far more. The numbers are on the [performance page](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/docs/performance.md).

## The build fails or aspects are missing after a package update

A build process may still hold the old version. Stop the build processes and rebuild everything, see [Troubleshooting](https://github.com/vescon/MethodBoundaryAspect.Fody#troubleshooting).

## Which platforms are supported?

.NET Framework 4.6.2 and later, and everything that supports .NET Standard 2.0, including current .NET versions. Native AOT is not tested.

## I found a bug or miss a feature

Please [open an issue](https://github.com/vescon/MethodBoundaryAspect.Fody/issues/new/choose). Report security problems [privately](https://github.com/vescon/MethodBoundaryAspect.Fody/security/advisories/new).
