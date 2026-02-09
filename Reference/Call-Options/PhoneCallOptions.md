## `extends` [`CallOptions`](./CallOptions)

- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions(), recordingOptions: RecordingOptions = RecordingOptions(), customData: CustomData = [:], from: String? = nil, autoReconnect: Bool = false, machineDetectionOptions: MachineDetectionOptions? = nil)`](#init)
- [`from: String`](#from)
- [`machineDetectionOptions: MachineDetectionOptions?`](#machine-detection-options)

\
\
<a name="init"></a>

## `init(audio, audioOptions, recordingOptions, customData, from, autoReconnect, machineDetectionOptions)`

### Description

Creates an instance of `PhoneCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Optional recording configuration to be used when making
  a call.
- `customData`: [`CustomData`](./CustomData) - Optional object containing custom additional information related to the
  outgoing call. Empty by default.
- `from`: [`String?`](https://developer.apple.com/documentation/swift/string) - Optional value representing a phone
  number which will be displayed on the called device as the Caller ID when making phone calls via
  [`callPhone`](./InfobipRTC#call-phone) method.
- `autoReconnect`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Optional flag indicating whether
  reconnect should be enabled for the call. Disabled by default.
- `machineDetectionOptions`: [`MachineDetectionOptions?`](./MachineDetectionOptions) - Optional configuration for
  machine detection during the call.

### Returns

- [`PhoneCallOptions`](./PhoneCallOptions) - Instance of the `PhoneCallOptions`.

### Example

```swift
let customData = ["userId": "bgxy-as45-ddf3"]
let machineDetectionOptions = MachineDetectionOptions(enabled: true)
let phoneCallOptions = PhoneCallOptions(customData: customData, from: "33712345678", machineDetectionOptions: machineDetectionOptions)
```

\
\
<a name="from"></a>

## `from: String`

### Description

Getter for the `from` field.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `from` field representing a phone
  number which will be displayed on the called device as the Caller ID.

### Example

```swift
let from = PhoneCallOptions().from
```

\
\
<a name="machine-detection-options"></a>

## `machineDetectionOptions: MachineDetectionOptions?`

### Description

Getter for the `machineDetectionOptions` field.

### Returns

- [`MachineDetectionOptions?`](./MachineDetectionOptions) - Value of the `machineDetectionOptions` field containing
  configuration for machine detection during the call.

### Example

```swift
let machineDetectionOptions = MachineDetectionOptions(enabled: true)
let phoneCallOptions = PhoneCallOptions(machineDetectionOptions: machineDetectionOptions)
let options = phoneCallOptions.machineDetectionOptions
```
