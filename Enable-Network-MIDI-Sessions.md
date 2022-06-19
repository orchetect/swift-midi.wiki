To allow Network MIDI connections via Apple's built-in network MIDI feature, enable it by setting the desired connection policy. This is an app process-wide global setting and is not `Manager` instance-specific, so it is accessed as a static method.

```swift
MIDI.IO.setNetworkSession(policy: .anyone)
```

## macOS Entitlements

If the application is sandboxed, ensure the Incoming and Outgoing Connections entitlements are added to your build target:

![App Sandbox Network Entitlements](Enable-Network-MIDI-Sessions/sandbox-network.png)

## iOS Entitlements

No special entitlements are necessary on iOS.