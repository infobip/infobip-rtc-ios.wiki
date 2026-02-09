- [`reason: String`](#reason)

\
\
<a name="reason"></a>

## `reason`

### Description

Read-only property that represents the reason why machine detection has failed.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `reason` field containing the reason
  for the failure.

### Example

```swift
func onMachineDetectionFailed(_ machineDetectionFailedEvent: MachineDetectionFailedEvent) {
    os_log("Machine detection failed: %@.", machineDetectionFailedEvent.reason)
}
```
