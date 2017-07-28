Many DI containers require you to create objects by invoking some method on their container class. This method then goes through the effort of creating a new instance of the requested type, and repeats the process for each constructor parameter.

AutoDI takes a slightly different approach. You can simply instantiate the objects and AutoDI will inject the parameters at the beginning of the constructor.

Consider the following:
```C#
using AutoDI;

public class Program
{
    public static void Main(string[] args)
    {
        var manager = new Manager();
    }
}

public class Manager
{
    private readonly IService _service;
    public Manager([Dependency] IService service = null)
    {
        _service = service ?? throw new ArgumentNullException(nameof(service));
    }
}

public interface IService { }

public class Service : IService { }
```

In this case the `service` parameter in Manager will be resolved at the beginning of the constructor before the `_service = service ?? throw new ArgumentNullException(nameof(service));`. AutoDI does this by generating code at the beginning of the constructor. Like the code above, you can ensure that the dependency is resolved by simply checking the parameter for null.

It is important to note that these dependencies are only resolved by AutoDI if the values are null. This allows for you to specify alternate instances rather than letting AutoDI resolve them. This is very useful when it comes to unit testing because it allows passing mock objects for the dependencies. Because the constructor parameters are not null in this case AutoDI does not resolve the dependencies.  


In addition to constructor parameters AutoDI can also provide property injection.
The above code could be re-written as follows:
```C#
using AutoDI;

public class Program
{
    public static void Main(string[] args)
    {
        var manager = new Manager();
    }
}

public class Manager
{
    [Dependency]
    private IService Service { get; }
}

public interface IService { }

public class Service : IService { }
```

In this case AutoDI will automatically inject code inside of the generated default constructor to resolve the property dependency. You will also notice in the examples that it is a private readonly property. Because AutoDI resolves dependencies inside of the object's constructor it can easily handle property injection, even when the properties are private or read only.

If you want to resolve a dependency manually you can also do this by getting an instance of the resolver and invoking the `Resolve<TService>()` method.
```C# 
AutoDI.IDependencyResolver resolver = AutoDI.DependencyResolver.Get();
IService service = resolver.Resolve<IService>();
```