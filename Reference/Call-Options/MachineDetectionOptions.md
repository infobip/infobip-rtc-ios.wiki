- [`init(enabled: Bool, detectionTime: Double = 3.7)`](#init)
- [`enabled: Bool`](#enabled)
- [`detectionTime: Double`](#detection-time)

\
\
<a name="init"></a>

## `init(enabled, detectionTime)`

### Description

Creates an instance of `MachineDetectionOptions`.

### Arguments

- `enabled`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if machine detection should be
  enabled for the call. Disabled by default.
- `detectionTime`: [`Double`](https://developer.apple.com/documentation/swift/double) - Duration in seconds for which
  machine detection will run. Default value is `3.7` seconds. Shorter detection times (as little as 1 second) help
  identify voicemail pickup quickly, while longer detection times (up to 5 seconds) improve the accuracy of
  distinguishing between humans and machines.

### Returns

- [`MachineDetectionOptions`](./MachineDetectionOptions) - Instance of the `MachineDetectionOptions`.

### Example

```swift
let machineDetectionOptions = MachineDetectionOptions(enabled: true, detectionTime: 5)
```

\
\
<a name="enabled"></a>

## `enabled: Bool`

### Description

Getter for the `enabled` field.

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `enabled` field indicating whether
  machine detection is enabled for the call.

### Example

```swift
let machineDetectionOptions = MachineDetectionOptions(enabled: true)
let enabled = machineDetectionOptions.enabled
```

\
\
<a name="detection-time"></a>

## `detectionTime: Double`

### Description

Getter for the `detectionTime` field.

### Returns

- [`Double`](https://developer.apple.com/documentation/swift/double) - Value of the `detectionTime` field indicating the
  duration in seconds for which machine detection will run.

### Example

```swift
let machineDetectionOptions = MachineDetectionOptions(enabled: true, detectionTime: 5)
let detectionTime = machineDetectionOptions.detectionTime
```
