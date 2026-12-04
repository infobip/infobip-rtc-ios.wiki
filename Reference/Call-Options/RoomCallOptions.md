- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions(), video: Bool = false, videoOptions: VideoOptions = VideoOptions(), recordingOptions: RecordingOptions = RecordingOptions(), customData: CustomData = [:], dataChannel: Bool = false, autoReconnect: Bool = false, platformOptions: PlatformOptions = PlatformOptions())`](#init)
- [`audio: Bool`](#audio)
- [`audioOptions: AudioOptions`](#audio-options)
- [`video: Bool`](#video)
- [`videoOptions: VideoOptions`](#video-options)
- [`recordingOptions: RecordingOptions`](#recording-options)
- [`customData: CustomData`](#custom-data)
- [`dataChannel: Bool`](#data-channel)
- [`autoReconnect: Bool`](#auto-reconnect)
- [`platformOptions: PlatformOptions`](#platform-options)

\
\
<a name="init"></a>

## `init(audio, audioOptions, video, videoOptions, recordingOptions, customData, dataChannel, autoReconnect, platformOptions)`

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
  outgoing call. Empty by default.
- `dataChannel`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the data
  channel should be created for the call. Disabled by default.
- `autoReconnect`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Optional flag indicating whether
  reconnect should be enabled for the room call. Disabled by default.
- `platformOptions`: [`PlatformOptions`](./PlatformOptions) - CPaaS X application and entity association
  for the local participant's call when joining the room. Defaults to a new `PlatformOptions()` instance with both
  `applicationId` and `entityId` set to `nil`.

### Returns

- [`RoomCallOptions`](./RoomCallOptions) - Instance of the `RoomCallOptions`.

### Example

```swift
let customData = ["userId": "bgxy-as45-ddf3"]
let platformOptions = PlatformOptions(applicationId: "my-application-id", entityId: "my-entity-id")
let roomCallOptions = RoomCallOptions(
    video: true,
    videoOptions: VideoOptions(CameraOrientation.back),
    customData: customData,
    platformOptions: platformOptions
)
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

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `dataChannel` field indicating whether
  the
  data channel should be created for a call.

### Example

```swift
let dataChannel = RoomCallOptions().dataChannel
```


\
\
<a name="auto-reconnect"></a>

## `autoReconnect`

### Description

Getter for the `autoReconnect` field.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `autoReconnect` field indicating whether the
  room call should automatically reconnect.

### Example

```swift
let autoReconnect = RoomCallOptions().autoReconnect
```

\
\
<a name="platform-options"></a>

## `platformOptions`

### Description

Getter for the `platformOptions` field. These options associate the local participant's call with a CPaaS X
application and entity when joining the room.

### Arguments

- `none`

### Returns

- [`PlatformOptions`](./PlatformOptions) - CPaaS X application and entity association for the local participant's call,
  defaulting to a new `PlatformOptions()` instance with both `applicationId` and `entityId` set to `nil`.

### Example

```swift
let platformOptions = PlatformOptions(applicationId: "my-application-id", entityId: "my-entity-id")
let roomCallOptions = RoomCallOptions(platformOptions: platformOptions)
let applicationId = roomCallOptions.platformOptions.applicationId
let entityId = roomCallOptions.platformOptions.entityId
```
