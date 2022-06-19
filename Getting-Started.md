This is a basic guide intended to give the most essential information on getting set up and running with MIDIKit.

There are many more features and aspects to the library that can be discovered through additional documentation and example projects.

## Import the Library

Add MIDIKit to your project, and import it.

```swift
import MIDIKit
```

## Create a Manager Instance

Create an instance of `MIDI.IO.Manager` within a lifecycle scope that makes sense for your app. 

Typically MIDI functionality is scoped at an app-level, and a single `Manager` instance can be stored in your AppDelegate or even at top level as a global singleton.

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

## Start the Manager

> ⚠️ Once the manager instance is created, you must call `start()` before you can create and connections or ports. Subsequent calls to start() have no effect after it is first successfully called.

> ⚠️ Typically you should only start the manager once, usually at app launch or when MIDI services are first required in your application. The Manager will dispose of itself and all of its ports and connections upon deinit.

> ⚠️ DO NOT destroy and create new Managers during the lifecycle of your application.

```swift
do {
    try midiManager.start()
} catch let err {
    print("Error while starting MIDI manager: \(err)")
}
```

## Enable Network MIDI Sessions

To allow Network MIDI connections via Apple's built-in network MIDI feature, enable it by setting the desired connection policy. This is an app process-wide global setting and is not `Manager` instance-specific, so it is accessed as a static method.

```swift
MIDI.IO.setNetworkSession(policy: .anyone)
```

If the application is sandboxed, ensure the Incoming and Outgoing Connections entitlements are added to your build target:

![App Sandbox Network Entitlements](Getting-Started/sandbox-network.png)

## Remove a Virtual Port or Managed Connection

To remove an individual virtual port or connection owned by the `Manager` and dispose of it in the system, call the relevant remove method:

```swift
midiManager.remove(.input, .withTag("VirtualInputTagHere"))
midiManager.remove(.output, .withTag("VirtualOutputTagHere"))
midiManager.remove(.inputConnection, .withTag("InConnTagHere"))
midiManager.remove(.outputConnection, .withTag("OutConnTagHere"))
```

Additionally, you can remove all of a certain type:

```swift
midiManager.remove(.input, .all)
midiManager.remove(.output, .all)
midiManager.remove(.inputConnection, .all)
midiManager.remove(.outputConnection, .all)
```

Or remove all ports and connections that are owned by the `Manager` at once:

```swift
midiManager.removeAll()
```

## Cleanup

All cleanup is done automatically in MIDIKit and no specific methods are required to be called before application termination.

- `MIDI.IO.Manager` will dispose of itself and all of its owned virtual ports and connections
- When removing individual ports or connections from a `Manager`, they will dispose of themselves

## Next Steps

From here, you have laid the necessary groundwork to set up ports and connections.

- Create [Virtual MIDI Ports](Virtual-MIDI-Ports)
- Create [Managed Connections](Managed-Connections)
- Learn about powerful [Event Filters](Event-Filters)
- Explore the [Example](../blob/main/Examples/) projects