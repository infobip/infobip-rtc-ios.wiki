- [`init(audio: Bool = false, audioOptions: AudioOptions = AudioOptions(), recordingOptions: RecordingOptions = RecordingOptions(), customData: CustomData = EmptyCustomData)`](#init)
- [`audio: Bool`](#audio)
- [`audioOptions: AudioOptions`](#audio-options)
- [`recordingOptions: RecordingOptions`](#recording-options)
- [`customData: CustomData`](#custom-data)

\
\
<a name="init"></a>

## `CallOptions(audio, audioOptions, recordingOptions, customData)`

### Description

Creates an instance of `CallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making
  a call.
- `customData`: [`CustomData`](./CustomData) - Optional object containing custom additional information.
  [`EmptyCustomData`](./EmptyCustomData) by default.

### Returns

- [`CallOptions`](./CallOptions) - Instance of the `CallOptions`.

### Example

```swift
let customData = ["userId": "bgxy-as45-ddf3"]
let callOptions = CallOptions(audio: false, customData: customData)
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
let audio = CallOptions().audio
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
let audioOptions = CallOptions().audioOptions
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
let recordingOptions = CallOptions().recordingOptions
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
let customData = CallOptions().customData
```