## `extends` [`CallOptions`](./CallOptions)

- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions(), recordingOptions: RecordingOptions = RecordingOptions(), video: Bool = false, videoOptions: VideoOptions = VideoOptions(), customData: CustomData = [:], dataChannel: Bool = false, autoReconnect: Bool = false, platformOptions: PlatformOptions = PlatformOptions())`](#init)
- [`video: Bool`](#video)
- [`videoOptions: VideoOptions`](#video-options)
- [`dataChannel: Bool`](#data-channel)

\
\
<a name="init"></a>

## `init(audio, audioOptions, recordingOptions, video, videoOptions, customData, dataChannel, autoReconnect, platformOptions)`

### Description

Creates an instance of `WebrtcCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making
  a call.
- `video`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local video
  should be enabled for the call. Disabled by default.
- `videoOptions`: [`VideoOptions`](./VideoOptions) - Optional video configuration to be used when making a call.
- `customData`: [`CustomData`](./CustomData) - Optional object containing custom additional information.
  Empty by default. This object will be forwarded to the remote endpoint in the incoming call event.
- `dataChannel`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the data
  channel should be created for the call. Disabled by default.
- `autoReconnect`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Optional flag indicating whether
  reconnect should be enabled for the call. Disabled by default.
- `platformOptions`: [`PlatformOptions`](./PlatformOptions) - CPaaS X application and entity association
  for the call. Defaults to a new `PlatformOptions()` instance with both `applicationId` and `entityId` set to `nil`.

### Returns

- [`WebrtcCallOptions`](./WebrtcCallOptions) - Instance of the `WebrtcCallOptions`.

### Example

```swift
let customData = ["userId": "bgxy-as45-ddf3"]
let platformOptions = PlatformOptions(applicationId: "my-application-id", entityId: "my-entity-id")
let webrtcCallOptions = WebrtcCallOptions(
    video: true,
    videoOptions: VideoOptions(CameraOrientation.back),
    customData: customData,
    platformOptions: platformOptions
)
```

\
\
<a name="video"></a>

## `video`

### Description

Getter for the `video` field.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `video` field indicating whether the
  call should include local video.

### Example

```swift
let video = WebrtcCallOptions().video
```

\
\
<a name="video-options"></a>

## `videoOptions`

### Description

Getter for the `videoOptions` field.

### Arguments

- `none`

### Returns

- [`VideoOptions`](./VideoOptions) - Value of the `videoOptions` field containing video configuration.

### Example

```swift
let videoOptions = WebrtcCallOptions().videoOptions
```

\
\
<a name="data-channel"></a>

## `dataChannel`

### Description

Getter for the `dataChannel` field.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `dataChannel` field indicating whether
  the data channel should be created for a call.

### Example

```swift
let dataChannel = WebrtcCallOptions().dataChannel
```
