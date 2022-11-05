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