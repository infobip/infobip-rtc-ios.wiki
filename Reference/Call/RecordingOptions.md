- [`init(_ audio: Bool = false, _ video: Bool = false)`](#init)
- [`audio: Bool`](#audio)
- [`video: Bool`](#video)

<a name="init"></a>

## `RecordingOptions(_ audio, _ video)`

### Description

Creates an instance of the `RecordingOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if audio should be recorded. `false`
  by default.
- `video`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if video should be recorded. `false`
  by default.

### Returns

- [`RecordingOptions`](./RecordingOptions) - Instance of the `RecordingOptions`.

### Example

```swift
let recordingOptions = RecordingOptions(true, true)
```

<a name="audio"></a>

## `audio`

### Description

Getter for the `audio` field.

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `audio` field. `true` if audio stream
  should be recorded, otherwise `false`.

### Example

```swift
let call = InfobipRTC.getActiveCall()
let recordingOptions = call.options.recordingOptions
os_log("Audio stream is being recorded: %@", recordingOptions.audio)
```

<a name="video"></a>

## `video: Bool`

### Description

Getter for the `video` field.

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `video` field. `true` if video stream
  should be recorded, otherwise `false`.

### Example

```swift
let call = InfobipRTC.getActiveCall()
let recordingOptions = call.options.recordingOptions
os_log("Video stream is being recorded: %@", recordingOptions.video)
```
