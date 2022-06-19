## 1. Create a Manager Instance

Create an instance of `MIDI.IO.Manager` within a lifecycle scope that makes sense for your app. 

- Typically MIDI functionality is scoped at an app-level since only one Manager is needed for an entire application's MIDI needs.
- A `Manager` instance can be stored globally, perhaps in your AppDelegate.

Parameters:

- `clientName` is an internal name used only to identify the manager instance to Core MIDI
- `model` is the user-visible model name of your app that is included in the meta-data of virtual ports you create
- `manufacturer` is the user-visible manufacturer, or company name of your app that is included in the meta-data of virtual ports you create

```swift
let midiManager = MIDI.IO.Manager(
    clientName: "MyAppMIDIManager",
    model: "MyApp",
    manufacturer: "MyCompany"
)
```

> 💡 Typically a single `Manager` instance can handle all MIDI I/O needs for an entire application. It is fully encapsulated however, and it is possible to have more than one instance but even very large and demanding MIDI applications should still only require a single instance.

## 2. Start the Manager

Once the manager instance is created, you must call `start()` before you can create and connections or ports. Subsequent calls to `start()` have no effect after it is first successfully called.

Typically you should only start the manager once, usually at app launch or when MIDI services are first required in your application. The Manager will dispose of itself and all of its ports and connections upon deinit.

> ⚠️ DO NOT destroy and create new Managers during the lifecycle of your application. This is not harmful but it is unnecessary.

```swift
do {
    try midiManager.start()
} catch {
    print("Error while starting MIDI manager: \(error)")
}
```

## A Note About Cleanup

All cleanup is done automatically in MIDIKit and no specific methods are required to be called before application termination.

- `MIDI.IO.Manager` will dispose of itself and all of its owned virtual ports and connections
- When removing individual ports or connections from a `Manager`, they will dispose of themselves