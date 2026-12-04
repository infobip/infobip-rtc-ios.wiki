- [`audio: Bool`](#audio)
- [`audioOptions: AudioOptions`](#audio-options)
- [`recordingOptions: RecordingOptions`](#recording-options)
- [`customData: CustomData`](#custom-data)
- [`autoReconnect: Bool`](#auto-reconnect)
- [`platformOptions: PlatformOptions`](#platform-options)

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

\
\
<a name="platform-options"></a>

## `platformOptions`

### Description

Getter for the `platformOptions` field.

### Arguments

- `none`

### Returns

- [`PlatformOptions`](./PlatformOptions) - Value of the `platformOptions` field. Defaults to a new `PlatformOptions()`
  instance with both `applicationId` and `entityId` set to `nil`. For more details, see
  [documentation](https://www.infobip.com/docs/cpaas-x/application-and-entity-management).

### Example

```swift
let platformOptions = PlatformOptions(applicationId: "my-application-id", entityId: "my-entity-id")
let phoneCallOptions = PhoneCallOptions(platformOptions: platformOptions)
let applicationId = phoneCallOptions.platformOptions.applicationId
let entityId = phoneCallOptions.platformOptions.entityId
```
