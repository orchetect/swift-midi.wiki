![MIDIKit](General/midikit-banner.png)

# MIDIKit Wiki

This is a basic guide intended to give the most essential information on getting set up and running with MIDIKit.

There are many more features and aspects to the library that can be discovered through additional documentation and example projects.

## 1. Import the Library

Add MIDIKit to your project, and import it.

```swift
import MIDIKit
```

MIDIKit uses the global base namespace `MIDI`. All objects and types are nested within.

```swift
MIDI // Base namespace, containing common types
MIDI.IO // I/O related
MIDI.Event // MIDI events related
```

Optional MIDIKit [extensions](https://github.com/orchetect/MIDIKit#midikit-extensions) extend this namespace with their own if you decide to import them. Some examples:

```swift
MIDI.File // from MIDIKitSMF, Standard MIDI File related
MIDI.MTC // from MIDIKitSync, MIDI Timecode related
MIDI.HUI // from MIDIKitControlSurfaces, HUI protocol related
```

## 2. Set up the Manager

Follow [these steps](Setting-up-the-Manager) to create an instance of the MIDI Manager and start it.

## 3. Set up Network MIDI and Bluetooth if Needed

- [Enable Network MIDI Sessions](Enable-Network-MIDI-Sessions) on macOS or iOS
- Add [Bluetooth MIDI](Bluetooth-MIDI) connectivity to your iOS app

## 4. Learn how MIDIKit Value Types Work

MIDIKit was built to use smart hybrid MIDI event value types, simplifying the learning curve to adopting MIDI 2.0 and allowing for a form of value type-erasure. This results in the ability to use MIDI 1.0 values, MIDI 2.0 values, unit intervals or any combination of those - seamlessly regardless whether your platform supports MIDI 1.0 or MIDI 2.0.

Learn how MIDIKit's event [value types](Value-Types) work.

## 5. Next Steps

From here, you have laid the necessary groundwork to set up ports and connections.

- Create [Virtual MIDI Ports](Virtual-MIDI-Ports)
- Create [Managed Connections](Managed-Connections) to one or more MIDI ports in the system
- [Remove](Remove-a-Virtual-Port-or-Connection) a Virtual Port or Managed Connection that you created
- Learn about powerful [Event Filters](Event-Filters)
- Explore the [Example](../blob/main/Examples/) projects
  - Creating virtual ports and managed connections
  - Creating MIDI endpoint selection menus & controls and persisting user selections
  - Parsing and filtering received MIDI events
  - Setting up Bluetooth MIDI on iOS

## 6. Additional Features

MIDIKit contains additional abstractions.

- `MIDI.Note`: Struct representing a MIDI note with constructors and getters for note number, note name ("ie: A#-1"), and frequency in Hz and other metadata. Useful for generating UI labels with note names or calculating frequency for synthesis.
- `MIDI.Event.SeriesFilter`: Class allowing the configuration of zero or more MIDI event filters in series, capable of applying the filters to arrays of MIDI events.

## Documentation

MIDIKit includes extensive inline documentation. All structs, enums, types, methods and properties have help available.

Try <kbd>Option</kbd>-clicking on any in the Xcode code editor as you progress, and exploring autocomplete to discover methods and properties.

Additionally, see the [Example](../blob/main/Examples/) projects for demonstration of best practises in using MIDIKit.

## Troubleshooting

- [Simple MIDI listener class](Simple-MIDI-Listener-Class-Example)
- **Example projects build but do not run**: Ensure the project's scheme is selected in Xcode first.
- **Error -50**: This usually happens while trying to interact with the Manager before it's been started, or if your project is sandboxed or targets iOS and the appropriate app entitlements have not been added.
- **React Native**: [See this thread](https://github.com/orchetect/MIDIKit/issues/91) if you are having build errors.