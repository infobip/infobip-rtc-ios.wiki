- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions(), video: Bool = false, videoOptions: VideoOptions = VideoOptions(), recordingOptions: RecordingOptions = RecordingOptions(), customData: CustomData = EmptyCustomData, dataChannel: Bool = false, autoRejoin: Bool = false`](#init)
- [`audio: Bool`](#audio)
- [`audioOptions: AudioOptions`](#audio-options)
- [`video: Bool`](#video)
- [`videoOptions: VideoOptions`](#video-options)
- [`recordingOptions: RecordingOptions`](#recording-options)
- [`customData: CustomData`](#custom-data)
- [`dataChannel: Bool`](#data-channel)
- [`autoRejoin: Bool`](#auto-rejoin)

\
\
<a name="init"></a>

## `RoomCallOptions(audio, audioOptions, video, videoOptions, recordingOptions, customData, dataChannel, autoRejoin)`

### Description

Creates an instance of `RoomCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `video`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local video
  should be enabled for the call. Disabled by default.
- `videoOptions`: [`VideoOptions`](./VideoOptions) - Optional video configuration to be used when making a call.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making
  a call.
- `customData`: [`CustomData`](./CustomData) - Optional object containing custom additional information related to the
  outgoing call. [`EmptyCustomData`](./EmptyCustomData) by default.
- `dataChannel`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the data
  channel should be created for the call. Disabled by default.
- `autoRejoin`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the room call 
  should initiate rejoining process when connection is lost.

### Returns

- [`RoomCallOptions`](./RoomCallOptions) - Instance of the `RoomCallOptions`.

### Example

```swift
let customData = ["userId": "bgxy-as45-ddf3"]
let roomCallOptions = RoomCallOptions(video: true, videoOptions: VideoOptions(CameraOrientation.back), customData: customData)
```

\
\
<a name="audio"></a>

## `audio`

### Description

Getter for the `audio` field.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `audio` field indicating whether the
  call should include local audio.

### Example

```swift
let audio = RoomCallOptions().audio
```

\
\
<a name="audio-options"></a>

## `audioOptions`

### Description

Getter for the `audioOptions` field.

### Arguments

- `none`

### Returns

- [`AudioOptions`](./AudioOptions) - Value of the `audioOptions` field containing audio configuration.

### Example

```swift
let audioOptions = RoomCallOptions().audioOptions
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
let video = RoomCallOptions().video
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
let videoOptions = RoomCallOptions().videoOptions
```

\
\
<a name="recording-options"></a>

## `recordingOptions`

### Description

Getter for the `recordingOptions` field.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) - Value of the `recordingOptions` field containing recording configuration.

### Example

```swift
let recordingOptions = RoomCallOptions().recordingOptions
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
let customData = RoomCallOptions().customData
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

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `dataChannel` field indicating whether the
  data channel should be created for a call.

### Example

```swift
let dataChannel = RoomCallOptions().dataChannel
```

\
\
<a name="auto-rejoin"></a>

## `autoRejoin`

### Description

Getter for the `autoRejoin` field.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `autoRejoin` field indicating whether 
  the call should initiate rejoining process when the connection is lost.

### Example

```swift
let isAutoRejoin = RoomCallOptions().autoRejoin
```