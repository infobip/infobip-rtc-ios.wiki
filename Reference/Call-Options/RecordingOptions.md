- [`init(_ recordingType: RecordingType, videoRecordingQuality: VideoRecordingQuality)`](#init)
- [`recordingType: RecordingType`](#recording-type)
- [`videoRecordingQuality: VideoRecordingQuality`](#video-recording-quality)

\
\
<a name="init"></a>

## `init(recordingType, videoRecordingQuality)`

### Description

Creates an instance of the `RecordingOptions`.

### Arguments

- `recordingType`: [`RecordingType`](./RecordingType) - Optional enum value representing recording type preference.
  Default value is [`undefined`](./RecordingType#undefined).
- `videoRecordingQuality`: [`VideoRecordingQuality`](./VideoRecordingQuality) - Optional enum value representing video
  recording quality preference. Default value is [`undefined`](./VideoRecordingQuality#undefined).

### Returns

- [`RecordingOptions`](./RecordingOptions) - Instance of the `RecordingOptions`.

### Example

```swift
let recordingOptions = RecordingOptions(RecordingType.audio_and_video, videoRecordingQuality: VideoRecordingQuality.high)
```

\
\
<a name="recording-type"></a>

## `recordingType`

### Description

Getter for the `recordingType` field.

### Returns

- [`RecordingType`](./RecordingType) - Value of the `recordingType` field representing recording type preference.

### Example

```swift
let recordingType = RecordingOptions().recordingType
```

\
\
<a name="video-recording-quality"></a>

## `videoRecordingQuality`

### Description

Getter for the `videoRecordingQuality` field.

### Returns

- [`VideoRecordingQuality`](./VideoRecordingQuality) - Value of the `videoRecordingQuality` field representing video
  recording quality.

### Example

```swift
let videoRecordingQuality = RecordingOptions().videoRecordingQuality
```
