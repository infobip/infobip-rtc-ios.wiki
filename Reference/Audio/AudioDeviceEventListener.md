- [`onActiveAudioDeviceChanged(_ currentAudioDevice: AudioDeviceIdentifier)`](#on-active-audio-device-changed)
- [`onAvailableAudioDevicesChanged(_ newDeviceList: [AudioDeviceIdentifier])`](#on-available-audio-devices-changed)

\
\
<a name="on-active-audio-device-changed"></a>

## `onActiveAudioDeviceChanged(_ currentAudioDevice)`

### Description

Method that is triggered when the currently used audio device has changed.

### Arguments

- `currentAudioDevice`: [`AudioDeviceIdentifier`](./AudioDeviceIdentifier) - The identifier for the newly used audio device

### Returns

- `N/A`

\
\
<a name="on-available-audio-devices-changed"></a>

## `onAvailableAudioDevicesChanged(_ newDeviceList)`

### Description

Method that is triggered when the currently available audio devices have changed

### Arguments

- `newDeviceList`: [`[AudioDeviceIdentifier]`](./AudioDeviceIdentifier) - The list of identifiers for all available audio device

### Returns

- `N/A`
