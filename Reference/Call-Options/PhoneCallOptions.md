## `extends` [`CallOptions`](./CallOptions)

- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions(), recordingOptions: RecordingOptions = RecordingOptions(), from: String? = nil`](#init)
- [`from: String`](#from)

\
\
<a name="init"></a>

## `PhoneCallOptions(audio, audioOptions, recordingOptions, from)`

### Description

Creates an instance of `PhoneCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making a call.
- `from`: [`String?`](https://developer.apple.com/documentation/swift/string) - Optional value representing a phone number
  which will be displayed on the called device as the Caller ID when making phone calls via
  [`callPhone`](./InfobipRTC#call-phone) method.

### Returns

- [`PhoneCallOptions`](./PhoneCallOptions) - Instance of the `PhoneCallOptions`.

### Example

```swift
let phoneCallOptions = PhoneCallOptions(from: "33712345678")
```

\
\
<a name="from"></a>

## `from: String`

### Description

Represents a phone number which will be displayed on the called device as the Caller ID.
