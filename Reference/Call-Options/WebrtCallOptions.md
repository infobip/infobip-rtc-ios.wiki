## `extends` [`CallOptions`](./CallOptions)

- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions(), recordingOptions: RecordingOptions = RecordingOptions(), video: Bool = false, videoOptions: VideoOptions = VideoOptions(), customData: CustomData = EmptyCustomData`](#init)
- [`video: Bool`](#video)
- [`videoOptions: VideoOptions`](#video-options)
- [`customData: CustomData`](#custom-data)

\
\
<a name="init"></a>

## `WebrtcCallOptions(audio, audioOptions, recordingOptions, video, videoOptions, customData)`

### Description

Creates an instance of `WebrtcCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making a call.
- `video`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local video
  should be enabled for the call. Disabled by default.
- `videoOptions`: [`VideoOptions`](./VideoOptions) - Optional video configuration to be used when making a call.
- `customData`: [`CustomData`](./CustomData) - Optional object containing custom additional information. 
   [`EmptyCustomData`](./EmptyCustomData) by default. This object will be forwarded to the remote endpoint in the incoming call event.

### Returns

- [`WebrtcCallOptions`](./WebrtcCallOptions) - Instance of the `WebrtcCallOptions`.

### Example

```swift
let customData = ["userId": "bgxy-as45-ddf3"]
let webrtcCallOptions = WebrtcCallOptions(video: true, videoOptions: VideoOptions(CameraOrientation.back), customData: customData)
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
<a name="custom-data"></a>

## `customData`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`CustomData`](./CustomData) - Value of the `customData` field containing custom additional information.

### Example

```swift
let customData = WebrtcCallOptions().customData
```