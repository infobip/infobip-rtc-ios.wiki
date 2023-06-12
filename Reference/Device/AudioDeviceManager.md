- [`audioDeviceEventListener: AudioDeviceEventListener`](#audio-device-event-listener)
- [`activeDevice: AudioDevice`](#active-device)
- [`availableAudioDevices: [AudioDevice]`](#available-audio-devices)
- [`selectAudioDevice(_ audioDevice: AudioDevice)`](#select-audio-device)

\
\
<a name="audio-device-event-listener"></a>

## `audioDeviceEventListener`

### Description

Writable [AudioDeviceEventListener](./AudioDeviceEventListener) property representing the current listener which will
receive new audio device events.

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

Read-only [AudioDevice](./AudioDevice) property representing the currently used audio device. Can be `nil` during call
initialization.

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

Read-only [[AudioDevice]](./AudioDevice) property representing the list of currently available audio devices.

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

## `selectAudioDevice(_ audioDevice)`

### Description

Changes the currently active audio device to the specified audio device.

### Arguments

- `audioDevice`: [`AudioDevice`](./AudioDevice) - The audio device to be set as active.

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
