- [`onActiveAudioDeviceChanged(_ activeAudioDeviceChangedEvent: ActiveAudioDeviceChangedEvent)`](#on-active-audio-device-changed)
- [`onAvailableAudioDevicesChanged(_ availableAudioDevicesChangedEvent: AvailableAudioDevicesChangedEvent)`](#on-available-audio-devices-changed)

\
\
<a name="on-active-audio-device-changed"></a>

## `onActiveAudioDeviceChanged(_ activeAudioDeviceChangedEvent)`

### Description

Method that is triggered when the currently active audio device has changed.

### Arguments

- `activeAudioDeviceChangedEvent`: [`ActiveAudioDeviceChangedEvent`](./ActiveAudioDeviceChangedEvent) - An event
  instance containing a newly active audio device.

### Returns

- `N/A`

\
\
<a name="on-available-audio-devices-changed"></a>

## `onAvailableAudioDevicesChanged(_ availableAudioDevicesChangedEvent)`

### Description

Method that is triggered when the currently available audio devices have changed i.e. when a new audio device is
connected or previously connected audio device is disconnected.

### Arguments

- `availableAudioDevicesChangedEvent`: [`AvailableAudioDevicesChangedEvent`](./AvailableAudioDevicesChangedEvent) - An
  event instance containing a list of newly available audio devices.

### Returns

- `N/A`
