- [`isActive: Bool`](#is-active)
- [`name: String`](#name)
- [`portDescription: AVAudioSessionPortDescription`](#port-description)
- [`outputPortOverride: AVAudioSession.PortOverride`](#output-port-override)

\
\
<a name="is-active"></a>

## `isActive`

### Description

Read-only [bool](https://developer.apple.com/documentation/swift/bool) property indicating whether this device is currently being used.

\
\
<a name="name"></a>

## `name`

### Description

Read-only [string](https://developer.apple.com/documentation/swift/string) property containing a human-readable identifier for this audio device.

\
\
<a name="port-description"></a>

## `portDescription`

### Description

Read-only property containing the underlying [port description](https://developer.apple.com/documentation/avfaudio/avaudiosessionportdescription) for this audio device.

\
\
<a name="output-port-override"></a>

## `outputPortOverride`

### Description

Read-only property containing an [enum value](https://developer.apple.com/documentation/avfaudio/avaudiosession/portoverride) specifying which output port is being used
instead of the default one provided by `portDescription`.
