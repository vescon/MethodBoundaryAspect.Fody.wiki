MethodBoundaryAspect.Fody runs your own code when a method **starts, ends or throws**. You write that code once and put it on methods as an attribute:

```csharp
[Log]
public int Add(int a, int b) => a + b;
```

The calls are added to your assembly when the project is built, so nothing has to be registered or started.

## Where to start

1. **[Getting started](Getting-started)**: from an empty project to your first aspect in a few minutes
2. **[Recipes](Recipes)**: aspects to copy for logging, timing, caching, transactions, validation and more
3. **[FAQ](FAQ)**: "Why is my aspect not called?" and other frequent questions

## Words used here

- **Aspect:** your class with the code to run. It derives from `OnMethodBoundaryAspect` and is used as an attribute.
- **Weaving:** changing the compiled assembly so that a method calls the aspect. [Fody](https://github.com/Fody/Fody) does this in every build.
- **`args`:** the object every aspect method gets. It has the arguments, the return value, the exception and more.

## Reference

The wiki explains how to do things. All details are in the documentation of the repository, which always matches the version of the code:

- [README](https://github.com/vescon/MethodBoundaryAspect.Fody#readme): all features and limitations
- [Applying aspects](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/docs/applying-aspects.md): filters, order, inheritance
- [Changing the method behavior](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/docs/method-behavior.md)
- [Async methods](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/docs/async-methods.md)
- [Configuration](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/docs/configuration.md) and [build warnings](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/docs/build-warnings.md)
- [Changelog](https://github.com/vescon/MethodBoundaryAspect.Fody/blob/master/CHANGELOG.md)

Something missing or wrong? Please [open an issue](https://github.com/vescon/MethodBoundaryAspect.Fody/issues).
