This is a basic guide intended to give the most essential information on getting set up and running with MIDIKit.

There are many more features and aspects to the library that can be discovered through additional documentation and example projects.

## 1. Import the Library

Add MIDIKit to your project, and import it.

```swift
import MIDIKit
```

## 2. Set up the Manager

Follow [these steps](Setting-up-the-Manager.md) to create an instance of the MIDI Manager and start it.

## 3. Set up Network MIDI and Bluetooth if Needed

- [Enable Network MIDI Sessions](Enable-Network-MIDI-Sessions.md) on macOS or iOS
- Add [Bluetooth MIDI](Bluetooth-MIDI.md) connectivity to your iOS app

## 4. Next Steps

From here, you have laid the necessary groundwork to set up ports and connections.

- Create [Virtual MIDI Ports](Virtual-MIDI-Ports.md)
- Create [Managed Connections](Managed-Connections.md) to one or more MIDI ports in the system
- [Remove](Remove-a-Virtual-Port-or-Connection.md) a Virtual Port or Managed Connection that you created
- Learn about powerful [Event Filters](Event-Filters.md)
- Explore the [Example](../blob/main/Examples/) projects
  - Creating virtual ports and managed connections
  - Creating MIDI endpoint selection menus & controls and persisting user selections
  - Parsing and filtering received MIDI events
  - Setting up Bluetooth MIDI on iOS

## Documentation

MIDKit includes extensive inline documentation. All structs, enums, types, methods and properties have help available.

Try <kbd>Option</kbd>+clicking on any in the Xcode code editor as you progress, and exploring autocomplete to discover methods and properties.

Additionally, see the [Example](../blob/main/Examples/) projects for demonstration of best practises in using MIDKit.

## Troubleshooting

- [Simple MIDI listener class](Simple-MIDI-Listener-Class-Example)
- **Example projects build but do not run**: Ensure the project's scheme is selected in Xcode first.
- **Error -50**: This usually happens while trying to interact with the Manager before it's been started, or if your project is sandboxed or targets iOS and the appropriate app entitlements have not been added.
- **React Native**: [See this thread](https://github.com/orchetect/MIDIKit/issues/91) if you are having build errors.