- [`audio: Bool`](#audio)
- [`audioOptions: AudioOptions`](#audio-options)
- [`recordingOptions: RecordingOptions`](#recording-options)
- [`customData: CustomData`](#custom-data)
- [`autoReconnect: Bool`](#auto-reconnect)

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
let phoneCallOptions = PhoneCallOptions(audio: false)
let audio = phoneCallOptions.audio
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

- [`AudioOptions`](./AudioOptions) - Value of the `audioOptions` field indicating what configuration should be used for the audio.

### Example

```swift
let phoneCallOptions = PhoneCallOptions(audioOptions: AudioOptions(.lowData))
let audioOptions = phoneCallOptions.audioOptions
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

- [`RecordingOptions`](./RecordingOptions) - Value of the `recordingOptions` field indicating what recording configuration should 
  be used for the call.

### Example

```swift
let phoneCallOptions = PhoneCallOptions(recordingOptions: RecordingOptions(.audio))
let recordingOptions = phoneCallOptions.recordingOptions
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

- [`CustomData`](./CustomData) - Value of the `customData` field containing custom additional information defined as an object 
  of key-value [`String`](https://developer.apple.com/documentation/swift/string) pairs.

### Example

```swift
let phoneCallOptions = PhoneCallOptions(customData: ["city": "New York"])
let customData = phoneCallOptions.customData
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
  call should automatically reconnect.

### Example

```swift
let phoneCallOptions = PhoneCallOptions(autoReconnect: true)
let autoReconnect = phoneCallOptions.autoReconnect
```