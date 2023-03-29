- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions(), video: Bool = false, videoOptions: VideoOptions = VideoOptions(), recordingOptions: RecordingOptions = RecordingOptions()`](#init)
- [`audio: Bool`](#audio)
- [`audioOptions: AudioOptions`](#audio-options)
- [`video: Bool`](#video)
- [`videoOptions: VideoOptions`](#video-options)
- [`recordingOptions: RecordingOptions`](#recording-options)

\
\
<a name="init"></a>

## `RoomCallOptions(audio, audioOptions, video, videoOptions, recordingOptions)`

### Description

Creates an instance of `RoomCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `video`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local video
  should be enabled for the call. Disabled by default.
- `videoOptions`: [`VideoOptions`](./VideoOptions) - Optional video configuration to be used when making a call.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making a call.

### Returns

- [`RoomCallOptions`](./RoomCallOptions) - Instance of the `RoomCallOptions`.

### Example

```swift
let roomCallOptions = RoomCallOptions(video: true, videoOptions: VideoOptions(CameraOrientation.back))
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