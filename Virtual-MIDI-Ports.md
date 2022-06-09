# Virtual MIDI Ports

Virtual MIDI ports (endpoints) can be created in order to allow the user to send your app MIDI events or receive events that your app sends. These will appear in the system to other software as MIDI ports, similar to physical MIDI ports.

## Requirements

If the application is sandboxed, ensure the following entitlements are added to iOS and Catalyst build target:

- Background Modes
  - [x] Audio, AirPlay, and Picture in Picture

## Virtual Input

A virtual input port is created and owned by the `Manager` and will be disposed from the system either when you call `.remove(.output, .withTag())` on the `Manager` or when the `Manager` de-inits.

MIDI events are received on the `receiveHandler:` block on a background thread. If the code in this block may result in UI updates, ensure that you encapsulate it inside a `DispatchQueue.main.async { }` block.

> 💡 By forwarding received events to a handler method (ie: `receivedMIDIEvent(_:)` in this example), you can reuse the same handler method if there are multiple ports or connections that should be funneled to the same receive block. For simple event handling, it can be handled entirely within the `receiveHandler:` closure.

```swift
let inputTag = "Virtual_MIDI_In"

try midiManager.addInput(
    name: "MyApp MIDI In",
    tag: inputTag,
    uniqueID: .userDefaultsManaged(key: inputTag),
    receiveHandler: .events { [weak self] events in
        // Note: this handler will be called on a background thread
        // so call the next line on main if it may result in UI updates
        DispatchQueue.main.async {
            events.forEach { self?.receivedMIDIEvent($0) }
        }
    }
)

private func receivedMIDIEvent(_ event: MIDI.Event) {
    switch event {
    case .noteOn(let payload):
        print("NoteOn:", payload.note, payload.velocity, payload.channel)
    case .noteOff(let payload):
        print("NoteOff:", payload.note, payload.velocity, payload.channel)
    case .cc(let payload):
        print("CC:", payload.controller, payload.value, payload.channel)
    case .programChange(let payload):
        print("PrgCh:", payload.program, payload.channel)
        
    // etc...

    default:
        break
    }
}
```

### Filter Events

For simple and powerful event filtering API, see [Event Filters](Events/Event%20Filters.md).

## Virtual Output

A virtual output port is created and owned by the `Manager` and will be disposed from the system either when you call `.remove(.output, .withTag())` on the `Manager` or when the `Manager` de-inits.

```swift
let outputTag = "Virtual_MIDI_Out"

try midiManager.addOutput(
    name: "MyApp MIDI Out",
    tag: outputTag,
    uniqueID: .userDefaultsManaged(key: outputTag)
)
```

To send events, call the `.send(event:)` method on the `managedOutputs` dictionary in the `Manager` instance.

```swift
let output = midiManager.managedOutputs[outputTag]
try output?.send(event: .noteOn(60, velocity: .midi1(127), channel: 0x2))
try output?.send(event: .cc(11, value: .midi1(64), channel: 0x2))
```