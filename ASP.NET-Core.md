AutoDI was designed to bring the same nice dependency injection framework that ASP.NET Core developers enjoy to other platforms. However, AutoDI can still offer compile time construction of the dependency injection registration calls to ASP.NET projects. 
You can enabled this with a couple NuGet packages and a single line of code.

1. Install NuGet packages. `PM> Install-Package AutoDI.Fody` and `PM> Install-Package AutoDI.AspNetCore`
2. Ensure there is a FodyWeavers.xml file at the root of your project (its Build Action should be None). 
3. Add AutoDI to the list of Weavers to run. A simple example file looks like this:
```XML
<?xml version="1.0" encoding="utf-8" ?>
<Weavers>
  <AutoDI />
</Weavers>
```
4. Invoke the `UseAutoDI` on your IWebHostBuilder (typically in your main method).
```C#
using AutoDI.AspNetCore

public static void Main(string[] args)
{
    IWebHost host = new WebHostBuilder()
        .UseAutoDI()
    ...
}
```