# Creating the project 
Take a look at [creating-a-new-falco-plugin-project](https://github.com/mvenditto/Falco.Plugin.Sdk/wiki/Getting-Started#creating-a-new-falco-plugin-project) for details about creating the project itself.

# The DummyPlugin project
The source can be found at:
[Falco.Plugin.Sdk.DummyPlugin](https://github.com/mvenditto/Falco.Plugin.Sdk/tree/master/Falco.Plugin.Sdk.DummyPlugin)

The projects implements a dummy plugin with booth Event Sourcing and Field Extraction capabilities.
The plugins simply exports a counter field that gets incremented until it reaches a fixed value.

## Project structure
```
Falco.Plugin.Sdk.DummyPlugin/
├── Falco.Plugin.Sdk.DummyPlugin.csproj
└── Plugin.cs
```

## Usings
```cs
using Falco.Plugin.Sdk.Fields; // field extraction capability related types
using Falco.Plugin.Sdk.Events; // event sourcing capability related types
```
## Plugin "manifest" 
The core element of a plugin library is a class (`Plugin` in this sample) that:
  - is tagged with the `FalcoPlugin` attribute
  - implements the `IPlugin` interface (directly or extending `PluginBase` or `PluginBase<T>`)
  - exposes at least a capability by implementing one or booth `IEventSource` and `IFieldExtractor` interfaces
```cs
[FalcoPlugin(
    Id = 999,
    Name = "dummy_plugin",
    Description = "A dummy plugin",
    Contacts = "mvenditto",
    RequiredApiVersion = "2.0.0",
    Version = "1.0.0")]
public class Plugin : PluginBase, IEventSource, IFieldExtractor
{
  /* ... */
}
```
## PluginBase "overrides"
The full `Plugin` class implementation is:
```cs
public class Plugin : PluginBase, IEventSource, IFieldExtractor
{
	private const string _evtSource = "dummy_source";

	public string EventSourceName => _evtSource;

	public IList<string> EventSourcesToConsume => new List<string>
	{
	   _evtSource
	};

	public IList<OpenParam> OpenParameters => new List<OpenParam>
	{
		new(value: "file:///hello-world.bin",
			desc: "A resource that can be opened by this plugin. This is not used here and just serves an example.")
	};

	public IList<ExtractionField> Fields => new List<ExtractionField>
	{
		new(type: "uint64", name: "dummy.counter", display: "Counter value", desc:  "Current value of the internal counter")
	};

	public IEventSourceInstance Open(IList<OpenParam>? openParams)
	{
		return new CounterInstance();
	}

	public void Close(IEventSourceInstance instance)
	{
		instance.Dispose();
	}

	public void Extract(IExtractionRequest extraction, IEventReader evt)
	{
		var counter = BitConverter.ToInt32(evt.Data);
		extraction.SetValue((ulong)counter);
	}
}
```
More in detail:
  - the `EventSourceName` prop exposes the name of the `event_source` of this plugin
  - the `EventSourcesToConsume` prop is a list of event sources consumed by the field extraction of this plugin
    (return an empty list or a list with `EventSourceName` as the only entry to express that the plugin will only extract fields from its own event source)
  - `OpenParameters` if present, define the `OpenParam`s accepted by the `Open` function of the plugin
  - `Fields` as the name suggests, exposes the fields extracted by the plugin
     - in this example we define only the `dummy.counter` field of `uint64` type.

## The Event Source capability (`IEventSource`)
defines the methods that needs to be implemented to expose the event sourcing (aka events generation) functionality.
We already discussed `EventSourceName` and `OpenParams`, now let's talk about the `Open` and `Close` methods:
  - `Open(IList<OpenParam>?)` is called by the Falco plugin framework when it wants to open a new event source,
    the plugin must return an IEventSourceInstance ready to produce events. in this example a `CounterInstance` is returned.
    We will look into `CounterInstance` later on.
  ```cs
  public IEventSourceInstance Open(IList<OpenParam>? openParams)
  {
     return new CounterInstance();
  }
  ```
  - on the other side, `Close(IEventSourceInstance)` is called when a previously created event source instance must be closed.
    if no specific logics is required, disposing the event source should be enough.
  ```cs
  public void Close(IEventSourceInstance instance)
  {
     instance.Dispose();
  }
  ```
### CounterInstance
```cs
public class CounterInstance : PullEventSourceInstance
{
   public int Counter { get; set; }

	public CounterInstance() : base(batchSize: 10, eventSize: 8)
	{
		Counter = 1;
	}

	protected override void PullEvent(EventSourceInstanceContext ctx, IEventWriter evt)
	{
		var unixNano = (ulong)DateTimeOffset.Now.ToUnixTimeSeconds() * 1000000000;

		evt.Write(BitConverter.GetBytes(Counter));

		evt.SetTimestamp(unixNano);

		if (Counter >= 50)
		{
			ctx.IsEof = true;
		}

		Counter += 1;
	}
}
```
## Compiling and testing
1. Build the project on the Linux host
```sh
dotnet build Falco.Plugin.Sdk --no-incremental --configuration Release --runtime linux-x64 --no-self-contained
dotnet build Falco.Plugin.Sdk.Generators/Falco.Plugin.Sdk.Generators.csproj --no-incremental --configuration Release --runtime linux-x64 --no-self-contained
dotnet build Falco.Plugin.Sdk.DummyPlugin/Falco.Plugin.Sdk.DummyPlugin.csproj --configuration Release --runtime linux-x64 --no-self-contained
```
2. Check if we got the exports we expect to (spoiler, we do!) and try the plugin
<pre><samp>admin@someplace:~$ <kbd>tree /usr/share/falco</kbd>
/usr/share/falco/
└── plugins
    ├── libjson.so
    ├── libk8saudit.so
    └── dummy_plugin
        ├── Falco.Plugin.Sdk.dll
        ├── plugin_native.so
        ├── Falco.Plugin.Sdk.DummyPlugin.dll
        └── Falco.Plugin.Sdk.DummyPlugin.runtimeconfig.json</samp>
        
<samp>admin@someplace:~$ <kbd>nm -gD /usr/share/falco/plugins/dummy_plugin/plugin_native.so | grep plugin_</kbd>
0000000000003c70 T plugin_close
0000000000003aa0 T plugin_destroy
0000000000003d40 T plugin_event_to_string
0000000000003de0 T plugin_extract_fields
0000000000003b60 T plugin_get_contact
0000000000003b30 T plugin_get_description
0000000000003bf0 T plugin_get_event_source
0000000000003bc0 T plugin_get_id
0000000000003a30 T plugin_get_init_schema
0000000000003ad0 T plugin_get_last_error
0000000000003b00 T plugin_get_name
0000000000003cf0 T plugin_get_progress
0000000000003a00 T plugin_get_required_api_version
0000000000003b90 T plugin_get_version
0000000000003a60 T plugin_init
0000000000003cb0 T plugin_list_open_params
0000000000003d80 T plugin_next_batch
0000000000003c20 T plugin_open</samp>

<samp>admin@someplace:~$ <kbd>falco --plugin-info dummy_plugin</kbd>
Tue Nov  1 21:53:20 2022: Falco version: 0.33.0 (x86_64)
Tue Nov  1 21:53:20 2022: CLI args: falco --plugin-info dummy_plugin
Tue Nov  1 21:53:20 2022: Falco initialized with configuration file: /etc/falco/falco.yaml
Name: dummy_plugin
Description: A dummy plugin (nogen)
Contact: mvenditto
Version: 1.0.0
Capabilities:
  - Event Sourcing (ID=999, source='dummy_source')
  - Field Extraction

Init config schema type: Not available, plugin does not implement the init config schema functionality


Suggested open params:
file:///hello-world.bin: A resource that can be opened by this plugin. This is not used here and just serves an example.

admin@someplace:~$ █</samp></pre>
3. Configure a dummy rule and run the plugin

```yaml
- rule: Dummy counter rule
  desc: Dummy counter excedeed 25
  condition: (dummy.counter>=25)
  output: dummy.counter excedeed 25 value=%dummy.counter
  priority: DEBUG
  source: dummy_source
  tags: [dummy]
```
<pre><samp>admin@someplace:~$ <kbd>falco --enable-source dummy_source</kbd>
Sat Nov  5 18:08:52 2022: Falco version: 0.33.0 (x86_64)
Sat Nov  5 18:08:52 2022: CLI args: falco --enable-source dummy_source
Sat Nov  5 18:08:52 2022: Falco initialized with configuration file: /etc/falco/falco.yaml
Sat Nov  5 18:08:52 2022: Loading plugin 'json' from file /usr/share/falco/plugins/libjson.so
Sat Nov  5 18:08:52 2022: Loading plugin 'dummy_plugin' from file /usr/share/falco/plugins/dummy_plugin/plugin_native.so
Sat Nov  5 18:08:52 2022: Configured rules filenames:
Sat Nov  5 18:08:52 2022:    /etc/falco/falco_rules.yaml
Sat Nov  5 18:08:52 2022:    /etc/falco/falco_rules.local.yaml
Sat Nov  5 18:08:52 2022:    /etc/falco/rules.d
Sat Nov  5 18:08:52 2022: Loading rules from file /etc/falco/falco_rules.yaml
Sat Nov  5 18:08:52 2022: Loading rules from file /etc/falco/falco_rules.local.yaml
Sat Nov  5 18:08:52 2022: Watching /etc/falco/falco.yaml
Sat Nov  5 18:08:52 2022: Watching /etc/falco/falco_rules.yaml
Sat Nov  5 18:08:52 2022: Watching /etc/falco/falco_rules.local.yaml
Sat Nov  5 18:08:52 2022: Watching /etc/falco/rules.d folder
Sat Nov  5 18:08:52 2022: Starting health webserver with threadiness 8, listening on port 8765
Sat Nov  5 18:08:52 2022: Enabled event sources: dummy_source
Sat Nov  5 18:08:52 2022: Opening event source 'dummy_source'
Sat Nov  5 18:08:52 2022: Opening capture with plugin 'dummy_plugin'
18:08:52.000000000: Debug dummy.counter excedeed 25 value=25
18:08:52.000000000: Debug dummy.counter excedeed 25 value=26
18:08:52.000000000: Debug dummy.counter excedeed 25 value=27
18:08:52.000000000: Debug dummy.counter excedeed 25 value=28
18:08:52.000000000: Debug dummy.counter excedeed 25 value=29
18:08:52.000000000: Debug dummy.counter excedeed 25 value=30
18:08:52.000000000: Debug dummy.counter excedeed 25 value=31
18:08:52.000000000: Debug dummy.counter excedeed 25 value=32
Sat Nov  5 18:08:52 2022: Closing event source 'dummy_source'
18:08:52.000000000: Debug dummy.counter excedeed 25 value=33
18:08:52.000000000: Debug dummy.counter excedeed 25 value=34
18:08:52.000000000: Debug dummy.counter excedeed 25 value=35
18:08:52.000000000: Debug dummy.counter excedeed 25 value=36
18:08:52.000000000: Debug dummy.counter excedeed 25 value=37
18:08:52.000000000: Debug dummy.counter excedeed 25 value=38
18:08:52.000000000: Debug dummy.counter excedeed 25 value=39
18:08:52.000000000: Debug dummy.counter excedeed 25 value=40
18:08:52.000000000: Debug dummy.counter excedeed 25 value=41
18:08:52.000000000: Debug dummy.counter excedeed 25 value=42
18:08:52.000000000: Debug dummy.counter excedeed 25 value=43
18:08:52.000000000: Debug dummy.counter excedeed 25 value=44
18:08:52.000000000: Debug dummy.counter excedeed 25 value=45
18:08:52.000000000: Debug dummy.counter excedeed 25 value=46
18:08:52.000000000: Debug dummy.counter excedeed 25 value=47
18:08:52.000000000: Debug dummy.counter excedeed 25 value=48
18:08:52.000000000: Debug dummy.counter excedeed 25 value=49
18:08:52.000000000: Debug dummy.counter excedeed 25 value=50
Events detected: 26
Rule counts by severity:
   DEBUG: 26
Triggered rules by rule name:
   Dummy counter rule: 26

admin@someplace:~$ █</samp></pre>