## MSBuild output
AutoDI and Fody both output a lot of diagnostic information on build. If you are not seeing this in the Output window try turning up the MSBuild output verbosity. I find setting the output level to Detailed to be sufficient. 
In the output window search for "Fody/AutoDI:" to find the relevant messages.

## AutoDI output
AutoDI supports additional configuration controlling how much debug output it produces. If you are trying to debug an issue with the container I suggest turning up the log level to `Verbose`.

```xml
<AutoDI.Container DebugLogLevel="Verbose" />
```

The possible values are:
* None - no debug output will be produced
* Default - this is the normal setting
* Verbose - diagnostic level output, useful for debugging issues.

This setting will have no affect on warnings or errors.

## Fody seems to be grabbing the wrong weaver version
This can occasionally happen, especially if you are compiling the weavers locally. In short Fody does not handle a project that has multiple versions of the same weaver. The simplest options is to remove other versions of the weaver from your nuget packages directory.