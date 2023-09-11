## `extends` [`CallOptions`](./CallOptions)

- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions(), recordingOptions: RecordingOptions = RecordingOptions(), customData: CustomData = EmptyCustomData`](#init)

\
\
<a name="init"></a>

## `ViberCallOptions(audio, audioOptions, recordingOptions, customData)`

### Description

Creates an instance of `ViberCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making
  a call.
- `customData`: [`CustomData`](./CustomData) - Optional object containing custom additional information related to the
  outgoing call. [`EmptyCustomData`](./EmptyCustomData) by default.

### Returns

- [`ViberCallOptions`](./ViberCallOptions) - Instance of the `ViberCallOptions`.

### Example

```swift
let customData = ["userId": "bgxy-as45-ddf3"]
let viberCallOptions = ViberCallOptions(audio: true, customData: customData)
```
