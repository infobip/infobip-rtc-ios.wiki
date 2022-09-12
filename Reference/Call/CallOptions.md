- [`init(video: Bool = false, _ videoOptions: VideoOptions = VideoOptions(), recordingOptions: RecordingOptions = RecordingOptions(), _ customData: [String: Any] = [:])`](#init)
- [`video: Bool`](#video)
- [`videoOptions: VideoOptions`](#video-options)
- [`recordingOptions: RecordingOptions`](#recording-options)
- [`customData: [String: Any]`](#custom-data)

<a name="init"></a>

## `CallOptions(video, _ videoOptions, recordingOptions, _ customData)`

### Description

Creates an instance of `CallOptions`.

### Arguments

- `video`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local video
  should be enabled for the call. Disabled by default.
- `videoOptions`: [`VideoOptions`](./VideoOptions) - Optional video configuration to be used when making a call.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making
  a call.
- `customData`: [`[String: Any]`](https://developer.apple.com/documentation/swift/dictionary) - Optional object
  containing custom additional information. Empty by default. This object will be forwarded to the other peer in the
  incoming call event.

### Returns

- [`CallOptions`](./CallOptions) - Instance of the `CallOptions`.

### Example

```swift
let customData = ["userId": "bgxy-as45-ddf3"]
let callOptions = CallOptions(video: true, VideoOptions(CameraOrientation.back), recordingOptions: RecordingOptions(true), customData)
```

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
let video = CallOptions().video
```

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
let videoOptions = CalllOptions().videoOptions
```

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
let recordingOptions = CallOptions().recordingOptions
```

<a name="custom-data"></a>

## `customData`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`[String: Any]`](https://developer.apple.com/documentation/swift/dictionary) - Value of the `customData` field
  containing custom additional information.

### Example

```swift
let customData = CallOptions().customData
```
