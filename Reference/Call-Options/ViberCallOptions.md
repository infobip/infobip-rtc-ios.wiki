## `extends` [`CallOptions`](./CallOptions)

- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions(), recordingOptions: RecordingOptions = RecordingOptions(), customData: CustomData = [:], autoReconnect: Bool = false, platformOptions: PlatformOptions = PlatformOptions())`](#init)

\
\
<a name="init"></a>

## `init(audio, audioOptions, recordingOptions, customData, autoReconnect, platformOptions)`

### Description

Creates an instance of `ViberCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making
  a call.
- `customData`: [`CustomData`](./CustomData) - Optional object containing custom additional information related to the
  outgoing call. Empty by default.
- `autoReconnect`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Optional flag indicating whether reconnect should be enabled for the call. 
  Disabled by default.
- `platformOptions`: [`PlatformOptions`](./PlatformOptions) - CPaaS X application and entity association
  for the call. Defaults to a new `PlatformOptions()` instance with both `applicationId` and `entityId` set to `nil`.

### Returns

- [`ViberCallOptions`](./ViberCallOptions) - Instance of the `ViberCallOptions`.

### Example

```swift
let customData = ["userId": "bgxy-as45-ddf3"]
let platformOptions = PlatformOptions(applicationId: "my-application-id", entityId: "my-entity-id")
let viberCallOptions = ViberCallOptions(audio: true, customData: customData, platformOptions: platformOptions)
```
