AutoDI performs two main functions.
1. It provides a DI framework that can be leveraged in any C# application. Because it is built on  Microsoft.Extensions.DependencyInjection.Abstractions, the IServiceProvider abstraction is used to resolve dependencies. It is similar in design with the dependency injection in ASP.NET Core. AutoDI comes with its own backing dependency injection framework that is used by default. However, if you would prefer to use another DI framework you can easily swap it out.
2. At **compile time** it generates the registrations for the DI container. Many DI frameworks offer convention based approaches to building up service registrations within the DI container, this typically involves reflecting on an assembly at run-time to inspect its types and build up the appropriate registrations. Because the types in your assembly are nearly always known at compile time, AutoDI builds up the registrations at compile time, and then merely executes them at run-time. 

## Dependency Injection Framework

## Container Registrations / Dependency Resolution


AutoDI uses [Fody](https://github.com/Fody/Fody) to perform IL weaving, on your assembly, post-compile. 



 


Consider a simple constructor like this:
```C#
public class MyClass
{
  private readonly IService _service;
  public MyClass([Dependency("Extra Data")] IService service = null)
  {
    _service = service;
  }
}
```
AutoDI rewrites the [CIL](https://en.wikipedia.org/wiki/Common_Intermediate_Language) to functionally something like this:
```C#
public class MyClass
{
  private readonly IService _service;
  public MyClass([Dependency("Extra Data")] IService service = null)
  {
    var resolverRequest = new AutoDI.ResolverRequest(typeof(MyClass), new[]{typeof(IService)});
    AutoDI.IDependencyResolver resolver = AutoDI.DependencyResolver.Get(resolverRequest);
    if (resolver != null)
    {
      if (service == null)
      {
        service = resolver.Resolve<IService>("Extra Data");
      }
    }
    _service = service;
  }
}
```

It is important to note, that the dependencies are actually resolved _prior_ to calling any base constructors.
Functionally this means, that the following:
```C#
public class DerivedClass : BaseClass
{
  public DerivedClass([Dependency]IService service = null) : base(service)
  { }
}
public class BaseClass
{
  public BaseClass(IService service)
  {
    if (service == null) throw new ArgumentNullException(nameof(service));
  }
}
```
Gets changed to something like this (*invalid C#*):
```C#
public class DerivedClass : BaseClass
{
  public DerivedClass([Dependency]IService service = null)
  {
    var resolverRequest = new AutoDI.ResolverRequest(typeof(DerivedClass), new[]{typeof(IService)});
    AutoDI.IDependencyResolver resolver = AutoDI.DependencyResolver.Get(resolverRequest);
    if (resolver != null)
    {
      if (service == null)
      {
        service = resolver.Resolve<IService>();
      }
    }
    base(service);
  }
}
public class BaseClass
{
  public BaseClass(IService service)
  {
    if (service == null) throw new ArgumentNullException(nameof(service));
  }
}
```
You will notice that `BaseClass` remains unchanged because its constructor parameter was not decorated with the `AutoDI.DependencyAttribute`.

Because AutoDI is merely a compile-time abstraction that calls into AutoDI.DependencyResolver to get the AutoDI.IDependencyResolver, this leaves you the developer to implement the link between it and the DI container. AutoDI.Container seeks to alleviate some of that work by automatically building up a simple DI container at compile-time. 

By default AutoDI.Container.Fody attempts to inject this generated container class as the DependencyContainer at the beginning of the assembly's entry point method (ie. your Main method). For projects without an entry point method (such as a class library), you can manually set the generated container as the dependency resolver by calling `AutoDI.Container.AutoDIContainer.Inject();`


## Limitations
- Because it works by IL weaving extra commands into the constructor and requires you to opt-in by decorating constructor arguments, it is only possible to use this on assemblies that you control. 
Since attribute can only contain constant values, it is not possible to pass run-time values to the IDependencyResolver.Resolve method.
- It only checks the dependency parameters for null when choosing whether to resolve them or not. So dependency parameters that have a value passed to them will not be resolved. This allows for easy unit testing; simply pass your mocks as the parameters and it will not attempt to replace them.
