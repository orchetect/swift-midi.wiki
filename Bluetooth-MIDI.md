## Adding Bluetooth MIDI to Your iOS App

For setting up Bluetooth MIDI connectivity in an iOS app, see the following example projects:

- [iOS SwiftUI](../blob/main/Examples/iOS%20SwiftUI/BluetoothMIDI/) Example
- [iOS UIKit](../blob/main/Examples/iOS%20UIKit/BluetoothMIDI/) Example

## Operation

Once Bluetooth connectivity is implemented (see examples above), Bluetooth MIDI devices' ports simply show up as MIDI input or output endpoints in the system. Access them by getting these properties on your `Manager` instance:

- `midiManager.endpoints.inputs`
- `midiManager.endpoints.outputs`