- [`init(from: String? = nil, _ recordingOptions: RecordingOptions = RecordingOptions())`](#init)

<a name="init"></a>

## `CallPhoneNumberOptions(from, _ recordingOptions)`

### Description

Creates an instance of `CallPhoneNumberOptions`.

### Arguments

- `from`: [`String?`](https://developer.apple.com/documentation/swift/string) - Optional value representing phone number
  that will be displayed on the called device as the Caller ID when making phone number calls via
  [`callPhoneNumber`](./InfobipRTC#callPhoneNumber) method.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making
  a call.

### Returns

- [`CallPhoneNumberOptions`](./CallPhoneNumberOptions) - Instance of the `CallPhoneNumberOptions`.

### Example

```swift
let callPhoneNumberOptions = CallPhoneNumberOptions(from: "337522689", RecordingOptions(true))
```
