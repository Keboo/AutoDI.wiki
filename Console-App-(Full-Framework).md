This is an example using AutoDI to supplement a console app that uses the full .NET Framework.

1. Create an empty console project
2. Add a NuGet reference to [AutoDI.Fody](https://www.nuget.org/packages/AutoDI.Fody/) this will add the AutoDI [Fody weaver](https://github.com/Fody/Fody) as well as the [AutoDI](https://www.nuget.org/packages/AutoDI/) library. 
3. If this is the first Fody weaver you have added to your project, it will create a new `FodyWeavers.xml` at the root of your project. This file should have its Build Action set to None and contain a list of all of the weavers to be applied. A simple one with all of the AutoDI default configuration (see [configuration docs](Configuration) for more details) looks like this:
```XML
<?xml version="1.0" encoding="utf-8"?>
<Weavers>
  <AutoDI />
</Weavers>
```
4. Build your application. AutoDI will handle the mapping and registration of all of your services and classes, and inject them into the container when the application starts.
