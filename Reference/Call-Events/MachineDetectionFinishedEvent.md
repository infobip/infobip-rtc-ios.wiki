- [`detectionResult: String`](#detection-result)
- [`confidenceRating: ConfidenceRating`](#confidence-rating)

\
\
<a name="detection-result"></a>

## `detectionResult`

### Description

Read-only property that represents the result of the machine detection, indicating whether a human or a machine answered
the call.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `detectionResult` field indicating
  the detection result.

### Example

```swift
func onMachineDetectionFinished(_ machineDetectionFinishedEvent: MachineDetectionFinishedEvent) {
    os_log("Machine detection result: %@.", machineDetectionFinishedEvent.detectionResult)
}
```

\
\
<a name="confidence-rating"></a>

## `confidenceRating`

### Description

Read-only property that represents a map of confidence scores for each detection class.

### Returns

- [`ConfidenceRating`](./ConfidenceRating) - A map containing confidence scores for each detection class.

### Example

```swift
func onMachineDetectionFinished(_ machineDetectionFinishedEvent: MachineDetectionFinishedEvent) {
    let confidenceRating = machineDetectionFinishedEvent.confidenceRating
    for (key, value) in confidenceRating {
        os_log("Detection class: %@, confidence: %f", key, value)
    }
}
```
