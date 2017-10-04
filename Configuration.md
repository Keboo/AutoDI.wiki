There are two broad areas where you can configure AutoDI.
1. At compile time using the FodyWeavers.xaml file
2. At run time using the `[SetupMethodAttribute]`

## Compile time configuration
The following configurations are all specified within the AutoDI node in the FodyWeavers.xml file. All of the node names and attributes are case insensitive. These configurations are processed in order, so if there are rules that match the same type, the last one wins.

### Generate Registrations
Default: True
```xml
<AutoDI GenerateRegistrations="false" />
```
When this is true, AutoDI will construct a mapping of all types and build up all of the dependency registrations. These registrations are added at run time when AutoDI is initialized.

### Included assemblies
Default: _none_
```xml
<AutoDI>
  <Assembly Name="MyCompany.*" />
</AutoDI>
```
AutoDI will always scan the assembly being processed by the Fody weaver (ie. the assembly with the AutoDI.Fody nuget package installed) when building up the list of types to register. If there are additional dependent assemblies that AutoDI should also include you can specify them with an `<assembly />` node inside of the AutoDI node. The `Name` attribute is a regular expression that is used to match on the assembly's full name.

### Custom mapping
Default: _none_
```xml
<AutoDI>
  <Map From="Interfaces\.I(.*)" To="Services\.$1" Force="False" />
</AutoDI>
```
If you need to configure a specific mapping between types you can specify it with a `<map />` node. The `From` attribute is processed as a regular expression and is used to find all types that match (using the type's full name). The `To` attribute the performs a regular expression replacement to find the desired target type. If this target type is found a registration is generated.
AutoDI will also verify that the target type (specified in the `To` attribute) can be cast to the service type (specified in the `From` attribute). If the service type is not in the target type's hierarchy it will ignore the mapping. You can disable this check by setting the `Force` attribute to true (default is false).

### Object lifetime
Default: _none_
```xml
<AutoDI>
  <Type Name="Namespace\..+Service" Lifetime="Transient" />
</AutoDI>
```
Unless otherwise specified, the generated registrations by AutoDI have a lifetime of LazySingleton (see below). You can change the lifetime used for generated registration with a `<type />` node. The `Name` attribute is processed as a regular expression. All generated registrations whose target type's full name matches this pattern will use the specified lifetime.

AutoDI supports the following lifetimes:
* LazySingleton (Default) - A singleton instance. The object is not created until the first time it is requested.
* Singleton - A singleton instance. The object is created when AutoDI is instantiated.
* Scoped - A unique lazy singleton instances is created in each service scope.
* WeakTransient - A single instance is created and returned. The container holds a weak reference to the instance and will return the same instance as long as it is alive; otherwise a new instance is created.
* Transient - A new instance is created for each request.
* None - Used to un-register a type that may have been previously registered. 

You can also remove types that were previously mapped by simply setting the `Lifetime` attribute to None.
The following removes all types within the Exclude namespace.
```XML
<AutoDI>
  <type name="Exclude\..*" lifetime="None" />
</AutoDI>
```

# TODO

* Behaviors
* Map directives
* Type directives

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