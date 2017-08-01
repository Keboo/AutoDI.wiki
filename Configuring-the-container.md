The generated AutoDI container has several configurations that can be specified in the FodyWeavers.xml file. These can be used to further customize the behavior of the generated container.

By default the generated container will return null for all requests unless the type is mapped. A type may be registered (mapped) with one or more type keys. Any dependency request that matches one of the keys will get back an instance of the registered type.

## Container generation
If you want to use your own DI container, you can disable the generated AutoDI container by setting `GenerateContainer` to false (default is true):
```xml
<AutoDI GenerateContainer="false" />
```


The configurations below allow you to customize which types are registered and their corresponding keys.
These are always evaluated in the following order:
* Assembly directives 
* Behaviors
* Map directives
* Type directives

### Include assemblies
By default AutoDI.Container will only scan the main assembly when finding types to registers (some behaviors may use keys from other assemblies, but only if the registered type is in the main assembly).
To manually add other assemblies that should be scanned for types to register use the assembly directive.
```XML
<AutoDI.Behavior>
  <assembly name="MyOtherAssembly" />
</AutoDI.Behavior>
```

The `name` attribute is evaluated as a regular expression against the full name of the assembly.
The following includes all assemblies that start with "MyCompanyName".
```XML
<AutoDI.Behavior>
  <assembly name="^MyCompanyName" />
</AutoDI.Behavior>
```

### Behaviors
There are several built-in behaviors that the container may use when building up the list of types to register.
Behaviors are always evaluated first, this allows the other, more detailed configurations below to override them.

By default all behaviors on (Default).
This means the following two configurations are equivalent.
```XML
<AutoDI />
<AutoDI Behaviors="Default" />
```

If you specify the `behaviors` attribute, it will disable all behaviors except the ones you specify. In addition, multiple behaviors can be specified as a comma separated list:
```XML
<AutoDI Behaviors="SingleInterfaceImplementation,IncludeClasses" />
```

#### Behavior list

* **Default** - All behaviors are turned on. This is the default setting.
* **SingleInterfaceImplementation** - All classes that are the sole implementation of an interface are automatically registered with the interface as the key. 
```C#
public interface IService { ... }
public class Service : IService { ... }
```
All dependencies of `IService` will be automatically resolved with a `Service` instance.
* **IncludeClasses** - All classes are automatically registered with their own class type as the key. This allows for dependencies to be requested by their concrete type. Abstract classes are ignored.
* **IncludeBaseClasses** - All classes are automatically registered with their base classes as keys as long as they are the sole derived classes, and the type is not abstract.
* **IncludeDependentAutoDIAssemblies** - By default only the main assembly is scanned when selecting types to register. Enabling this behavior will also scan any referenced assembly that references AutoDI. This can be useful for shared class libraries.


### Manual type mapping
AutoDI container allows for manually specifying a type and its key by using the `map` directive. 

A simple example of mapping an interface to its given implementation.
```XML
<AutoDI>
  <map from="MyNamespace.IService" to="MyNamespace.Service" />
</AutoDI>
```

The `from` and `to` attributes are evaluated as [regular expressions](https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-language-quick-reference).

The following example maps all of the types in the Services namespace with their corresponding interface 
```XML
<AutoDI>
  <map from="Interfaces\.I(.*)" to="Services\.$1" />
</AutoDI>
```

For all of these mappings it will attempt to filter out any matches where it cannot find a type conversion between the key and the registered type. To disable this check you can specify the `force="true"` attribute. 
```XML
<AutoDI>
  <map from="Interfaces\.I(.*)" to="Services\.$1" force="true" />
</AutoDI>
```


### Object Lifetime
The AutoDI container supports four different lifetimes for registered objects.
* LazySingleton (Default) - A singleton instance. The object is not created until the first time it is requested.
* Singleton - A singleton instance. The object is created when the container is instantiated.
* WeakTransient - A single instance is created and returned. The container holds a weak reference to the instance and will return the same instance as long as it is alive; otherwise a new instance is created.
* Transient - A new instance is created for each request.
* None - Used to un-register a type that may have been previously registered.

Unless otherwise specified all registered types have a lifetime of LazySingleton. This can be modified using the type directive. 

For example, the following specifies that the Settings type should be registered as Transient.
```XML
<AutoDI>
  <type name="Settings" lifetime="Transient" />
</AutoDI>
```

The `name` attribute is evaluated as a [regular expression](https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-language-quick-reference).
The following changes the lifetime of all registered types to be WeakTransient.
```XML
<AutoDI>
  <type name=".*" lifetime="WeakTransient" />
</AutoDI>
```

You can also remove types that were previously registered by a behavior or map directive, buy simply setting the `lifetime` attribute to None.
The following removes all types within the Exclude namespace.
```XML
<AutoDI>
  <type name="Exclude\..*" lifetime="None" />
</AutoDI>
```

### Modifying the container at run-time
If run-time customisation is required you can directly manipulate the container's map.
The simplest option is to declare a setup method like this:

```C#
[AutoDI.Container.SetupMethod]
public static void InitializeContainer(AutoDI.Container.ContainerMap map)
{
    //Any needed run-time configuration here
}
```
The setup method must meet the following criteria:
- Must be static
- Must be in the main module of the assembly
- Must be public or internal
- Must take in a `ContainerMap` as its only argument

This method will be invoked when the container is created. This can occur before any of your code is run. If you need it to occur later manually injecting the container (see below).

_Note:_ Singletons will be instantiated _**after**_ the setup method. You can, however, still force them to be created by requesting them from the ContainerMap's `Get<T>()` method.

Alternatively you can directly get a reference to the generated container's map by doing the following.
```C#
AutoDI.ContainerMap map = AutoDI.AutoDIContainer.GetMap();
```

### Automatic resolution
AutoDI.Container will automatically resolve dependencies of System.Lazy<T> and System.Func<T> provided that T has been registered. In these cases a new Lazy<T> or Func<T> instance is created that references the AutoDI.Container.Get<T>() method.

Consider the following:
```C#
public interface IService { ... }
public class Service : IService { ... }

using AutoDI;

public class Class
{
    public Class([Dependency] IService service = null,
                 [Dependency] Lazy<IService> lazyService = null,
                 [Dependency] Func<IService> funcService = null)
    { 
        //All parameter are resolved.
    }
}
```

### Manually injecting the container
By default AutoDI.Container will attempt to find the entry method (ie. Main) and set itself as the AutoDI.DependencyResolver. 
You can disable this behavior by adding the following:
```XML
<AutoDIInjectContainer="false" />
```
You will then need to manually inject the container at any point you choose like this:
```C#
AutoDI.AutoDIContainer.Inject();
```
Both of these methods optionally take in an [Assembly](https://msdn.microsoft.com/en-us/library/system.reflection.assembly.aspx) reference. This must be the assembly that contains the generated AutoDIContainer.