## MSBuild output
AutoDI and Fody both output a lot of diagnostic information on build. If you are not seeing this in the Output window try turning up the MSBuild output verbosity. I find setting the output level to Detailed to be sufficient. 

In the output window search for "Fody/AutoDI:" to find the relevant messages.

Unless you have set the DebugLogLevel to None, you can also search for "Starting AutoDI Weaver" to find the start of the AutoDI output.


## Fody seems to be grabbing the wrong weaver version
This can occasionally happen, especially if you are compiling AutoDI locally. Fody does have some limitation around multiple versions of the same weaver. The simplest options is to remove other versions of the weaver from your nuget packages directory.