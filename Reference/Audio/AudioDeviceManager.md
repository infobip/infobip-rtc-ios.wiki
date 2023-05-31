- [`audioDeviceEventListener: AudioDeviceEventListener`](#audio-device-event-listener)
- [`activeDevice: AudioDeviceIdentifier`](#active-device)
- [`availableAudioDevices: [AudioDeviceIdentifier]`](#available-audio-devices)
- [`selectAudioDevice(_ identifier: AudioDeviceIdentifier)`](#select-audio-device)

\
\
<a name="audio-device-event-listener"></a>

## `audioDeviceEventListener`

### Description

Writable property for the audio device event listener.

### Returns

- [`AudioDeviceEventListener`](./AudioDeviceEventListener) - Value of the `audioDeviceEventListener` field representing the current 
listener which will receive new audio device events.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveCall() {
    call.audioDeviceManager.audioDeviceEventListener = createAudioDeviceEventListener()
}
```

\
\
<a name="active-device"></a>

## `activeDevice`

### Description

Getter for the `activeDevice` field.

### Returns

- [`AudioDeviceIdentifier`](./AudioDeviceIdentifier) - Value of the `activeDevice` field representing the
  currently used audio device. Can be `nil` during call initialization. 

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveCall() {
    let activeDevice = call.audioDeviceManager.activeDevice
}
```

\
\
<a name="available-audio-devices"></a>

## `availableAudioDevices`

### Description

Getter for the `availableAudioDevices` field.

### Returns

- [`[AudioDeviceIdentifier]`](./AudioDeviceIdentifier) - Value of the `availableAudioDevices` field representing the
  list of currently available audio devices.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveCall() {
    let availableDevices = call.audioDeviceManager.availableAudioDevices

}
```

\
\
<a name="select-audio-device"></a>

## `selectAudioDevice(_ identifier)`

### Description

Selects the specified audio device. 

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveCall() {
    let availableDevices = call.audioDeviceManager.availableAudioDevices
    try call.audioDeviceManager.selectAudioDevice(availableDevices.first!)
}
```
