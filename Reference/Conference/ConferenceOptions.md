- [`init(audio: Bool = true, video: Bool = false, _ videoOptions: VideoOptions = VideoOptions())`](#init)
- [`audio: Bool`](#audio)
- [`video: Bool`](#video)
- [`videoOptions: VideoOptions`](#video-options)

<a name="init"></a>

## `ConferenceOptions(audio, video, _ videoOptions)`

### Description

Creates an instance of `ConferenceOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the conference call. `true` if the local audio should be enabled. Enabled by default.
- `video`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local video
  should be enabled for the conference call. `true` if the local video should be enabled. Disabled by default.
- `videoOptions`: [`VideoOptions`](./VideoOptions) - Optional video configuration to be used when joining a conference
  call.

### Returns

- [`ConferenceOptions`](./ConferenceOptions) - Instance of the `ConferenceOptions`.

### Example

```swift
let conferenceOptions = ConferenceOptions(audio: false, video: true, VideoOptions(CameraOrientation.back))
```

<a name="audio"></a>

## `audio`

### Description

Getter for the `audio` field.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `audio` field.

### Example

```swift
let conferenceOptions = ConferenceOptions(audio: false, video: true, VideoOptions(CameraOrientation.back))
let audio = conferenceOptions.audio
```

<a name="video"></a>

## `video`

### Description

Getter for the `video` field.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `video` field.

### Example

```swift
let conferenceOptions = ConferenceOptions(audio: false, video: true, VideoOptions(CameraOrientation.back))
let video = conferenceOptions.video
```

<a name="video-options"></a>

## `videoOptions`

### Description

Getter for the `videoOptions` field.

### Arguments

- `none`

### Returns

- [`VideoOptions`](./VideoOptions) - Value of the `videoOptions` field.

### Example

```swift
let conferenceOptions = ConferenceOptions(audio: false, video: true, VideoOptions(CameraOrientation.back))
let videoOptions = conferenceOptions.videoOptions
```
