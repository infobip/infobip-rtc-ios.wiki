- [`init(_ recordingType: RecordingType)`](#init)
- [`recordingType: RecordingType`](#recording-type)

\
\
<a name="init"></a>

## `RecordingOptions(recordingType)`

### Description

Creates an instance of the `RecordingOptions`.

### Arguments

- `recordingType`: [`RecordingType`](./RecordingType) - Optional enum value representing recording type preference. 
   Default value is `undefinied`.

### Returns

- [`RecordingOptions`](./RecordingOptions) - Instance of the `RecordingOptions`.

### Example

```swift
let recordingOptions = RecordingOptions(RecordingType.audio_and_video)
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
