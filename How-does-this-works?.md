The aim of the project is to streamline the creation of Falco plugins in .NET.
Albeit .NET plugins cannot compete with cpp / go sdk based plugins in terms of perfomance,
there may be some interesting use cases (+ its just fun to develop!).

## Falco plugins
A falco plugin in no more than a native library that exposes a set of C symbols declared in [plugin_api.h](https://github.com/falcosecurity/libs/blob/master/userspace/plugin/plugin_api.h).

## .NET native exports
So the first step is to find out how to export symbols that can be called from C/C++.
A possible answers is the [DNNE](https://github.com/AaronRobinsonMSFT/DNNE) project by [AaronRobinson](https://github.com/AaronRobinsonMSFT).
To cut it short, DNNE makes it possible to annotate a method to be exported and to generate "bridge" code at copile time and produce a native library that calls the managed code. The following code will produce a native library that exports the `plugin_get_name` symbol.
```cs
[UnmanagedCallersOnly(EntryPoint = "plugin_get_name", CallConvs = new[] { typeof(CallConvCdecl) })]
public static IntPtr GetPluginName()
{
    return _pluginName;
}
```
## Falco.Sdk.Plugin.Generators
### `plugin_api.h` exports
The `Falco.Sdk.Plugin.Generators` package is a source generator itself that automatically generates the exports needed by DNNE to produce a native library. In our case it will produce a `{YourPlugin}_NativeExports.g.cs` that will define exports for the Falco's `plugin_api.h` symbols (automatically calling into `YourPlugin.cs`). The generator takes care of optional and required exports. For example it will define exports based on which interfaces (thus capabilities) the plugin class implements (namely IEventSource and IFieldExtractor).
### native library
Building a plugin project will produce few files, the one that needs to deployed are for example:
```
Falco.Plugin.Sdk.DummyPlugin/bin/Release/net6.0/linux-x64/
├── Falco.Plugin.Sdk.DummyPlugin.dll
├── Falco.Plugin.Sdk.DummyPlugin.runtimeconfig.json
├── Falco.Plugin.Sdk.dll
├── Microsoft.Extensions.ObjectPool.dll
├── Newtonsoft.Json.Schema.dll
├── Newtonsoft.Json.dll
└── plugin_native.so # the native entry-point called by Falco plugin framework
```
NOTE: if the plugin does not use the JSON schema configuration facility, the Newtonsoft.* assemblies can be cut off.

## Build pipeline
<img src="https://github.com/mvenditto/Falco.Plugin.Sdk/blob/master/docs/build_pipeline.png" width="500"/>