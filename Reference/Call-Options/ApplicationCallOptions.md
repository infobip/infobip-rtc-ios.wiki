- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions(), video: Bool = false, videoOptions: VideoOptions = VideoOptions(), customData: CustomData = [:], dataChannel: Bool = false, platformOptions: PlatformOptions? = nil, autoReconnect: Bool = false)`](#init)
- [`audio: Bool`](#audio)
- [`audioOptions: AudioOptions`](#audio-options)
- [`video: Bool`](#video)
- [`videoOptions: VideoOptions`](#video-options)
- [`customData: CustomData`](#custom-data)
- [`dataChannel: Bool`](#data-channel)
- [`platformOptions: PlatformOptions?`](#platform-options)
- [`autoReconnect: Bool`](#auto-reconnect)

\
\
<a name="init"></a>

## `init(audio, audioOptions, video, videoOptions, customData, dataChannel, platformOptions, autoReconnect)`

### Description

Creates an instance of `ApplicationCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `video`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local video
  should be enabled for the call. Disabled by default.
- `videoOptions`: [`VideoOptions`](./VideoOptions) - Optional video configuration to be used when making a call.
- `customData`: [`CustomData`](./CustomData) - Optional object containing custom additional information.
  Empty by default. This object will be forwarded to the backend application.
- `dataChannel`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the data
  channel should be created for the call. Disabled by default.
- `platformOptions`: [`PlatformOptions?`](./PlatformOptions) - Optional configuration of
  the [application and entity](https://www.infobip.com/docs/cpaas-x/application-and-entity-management) that the call
  should be associated with. Defaults to `nil`.
- `autoReconnect`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Optional flag indicating whether
  reconnect should be enabled for the call. Disabled by default.

### Returns

- [`ApplicationCallOptions`](./ApplicationCallOptions) - Instance of the `ApplicationCallOptions`.

### Example

```swift
let customData = ["userId": "bgxy-as45-ddf3"]
let platformOptions = PlatformOptions(applicationId: "my-application-id", entityId: "my-entity-id")
let applicationCallOptions = ApplicationCallOptions(
    audio: true,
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
let audio = ApplicationCallOptions().audio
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
let audioOptions = ApplicationCallOptions().audioOptions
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
let video = ApplicationCallOptions().video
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
let videoOptions = ApplicationCallOptions().videoOptions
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
let customData = ApplicationCallOptions().customData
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
let dataChannel = ApplicationCallOptions().dataChannel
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

- [`PlatformOptions?`](./PlatformOptions) - Value of the `platformOptions` field, or `nil` if no platform options were provided. For more
  details, see [documentation](https://www.infobip.com/docs/cpaas-x/application-and-entity-management).

### Example

```swift
let platformOptions = ApplicationCallOptions().platformOptions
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
let autoReconnect = ApplicationCallOptions().autoReconnect
```
