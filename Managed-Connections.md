Managed connections are smart MIDI connections owned and maintained by the MIDI `Manager`. They form connections to one or more endpoints and automatically reconnect if the target endpoints disappear and reappear in the system.

> 💡 In MIDIKit, a connection added to the `Manager` instance need only be added once in order to form and maintain a unidirectional connection to one or more MIDI ports in the system.
>
> As a managed connection, once added to the `Manager` it will automatically handle re-connecting to the target(s) for the lifecycle of the managed connection.
>
> If the target(s) are not present in the system at the time of creating the managed connection, the `Manager` will automatically subscribe to the target(s) if they appear. And if the target(s) disappear at any time, they will likewise be automatically re-subscribed once they appear again.

> 💡 You may create the connection without any target port(s) and add/remove them later by calling `.add(:)` or `.remove(:)` on the connection, or supply the target(s) at the time of creation.

## Managed Input Connection

A managed Input Connection receives events from one or more system outputs.

The connection will be reformed automatically if the target endpoint(s) disappear and reappear in the system. Which means you may even create the managed connection and supply target endpoint(s) if those endpoint(s) do not currently appear in the system, as they will be connected as soon as they appear.

Target endpoint(s) can be supplied upon managed connection creation, or added later.

```swift
try midiManager.addInputConnection(
    toOutputs: [],
    tag: "InputConnection1",
    receiveHandler: .events { [weak self] events in
        // Note: this handler will be called on a background thread
        // so call the next line on main if it may result in UI updates
        DispatchQueue.main.async {
            events.forEach { self?.receivedMIDIEvent($0) }
        }
    }
)
```

As a convenience, MIDIKit offers a way to automatically subscribe to receiving events from all MIDI outputs in the system by setting the `.allEndpoints` mode and filtering out `.owned()` endpoints owned by the `Manager`.

```swift
try midiManager.addInputConnection(
    toOutputs: [],
    tag: "InputConnection1",
    mode: .allEndpoints, // continually auto-add new outputs that appear
    filter: .owned(), // filter out Manager-owned virtual outputs
    receiveHandler: // add your handler here...
)
```

Add or remove target(s) from the connection at any time:

```swift
let conn = midiManager.managedInputConnections["InputConnection1"]

// add/remove endpoints from the system
conn?.add(outputs: [endpoint])
conn?.remove(outputs: [endpoint])

// add/remove based on criteria such as unique ID
conn?.add(outputs: [.uniqueID(uID)])
conn?.remove(outputs: [.uniqueID(uID)])
```

For simple and powerful event filtering API, see [Event Filters](Events/Event%20Filters.md).

## Managed Output Connection

A managed Output Connection sends events to one or more system inputs.

The connection will be reformed automatically if the target endpoint(s) disappear and reappear in the system. Which means you may even create the managed connection and supply target endpoint(s) if those endpoint(s) do not currently appear in the system, as they will be connected as soon as they appear.

Target endpoint(s) can be supplied upon managed connection creation, or added later.

```swift
try midiManager.addOutputConnection(
    toInputs: [],
    tag: "OutputConnection1"
)
```

To send events, call the `.send(event:)` method on the `managedOutputConnections` dictionary in the `Manager` instance.

```swift
let conn = midiManager.managedOutputConnections["OutputConnection1"]
try conn?.send(event: .noteOn(60, velocity: .midi1(127), channel: 0x2))
try conn?.send(event: .cc(11, value: .midi1(64), channel: 0x2))
```

Add or remove target(s) from the connection at any time:

```swift
let conn = midiManager.managedOutputConnections["OutputConnection1"]

// add/remove endpoints from the system
conn?.add(inputs: [endpoint])
conn?.remove(inputs: [endpoint])

// add/remove based on criteria such as unique ID
conn?.add(inputs: [.uniqueID(uID)])
conn?.remove(inputs: [.uniqueID(uID)])
```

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