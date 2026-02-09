## `extends` [`CallEventListener`](./CallEventListener)

- [`onMachineDetectionFinished(_ machineDetectionFinishedEvent: MachineDetectionFinishedEvent)`](#on-machine-detection-finished)
- [`onMachineDetectionFailed(_ machineDetectionFailedEvent: MachineDetectionFailedEvent)`](#on-machine-detection-failed)

\
\
<a name="on-machine-detection-finished"></a>

## `onMachineDetectionFinished(machineDetectionFinishedEvent)`

### Description

Method that is triggered
when [Automated Machine Detection (AMD)](https://www.infobip.com/docs/voice-and-video/calls#automated-machine-detection-understanding-calls-api)
has finished successfully. This event provides the detection result indicating whether a human or a machine answered the
call and a map of confidence scores for each detection class.

### Arguments

- `machineDetectionFinishedEvent`: [`MachineDetectionFinishedEvent`](./MachineDetectionFinishedEvent) - Event instance
  which contains the detection result and confidence ratings.

### Returns

- `N/A`

### Example

```swift
func onMachineDetectionFinished(_ machineDetectionFinishedEvent: MachineDetectionFinishedEvent) {
    os_log("Machine detection finished with result: %@", machineDetectionFinishedEvent.detectionResult)
}
```

\
\
<a name="on-machine-detection-failed"></a>

## `onMachineDetectionFailed(machineDetectionFailedEvent)`

### Description

Method that is triggered
when [Automated Machine Detection (AMD)](https://www.infobip.com/docs/voice-and-video/calls#automated-machine-detection-understanding-calls-api)
has failed containing the reason for the failure.

### Arguments

- `machineDetectionFailedEvent`: [`MachineDetectionFailedEvent`](./MachineDetectionFailedEvent) - Event instance which
  contains the reason for the failure.

### Returns

- `N/A`

### Example

```swift
func onMachineDetectionFailed(_ machineDetectionFailedEvent: MachineDetectionFailedEvent) {
    os_log("Machine detection failed: %@", machineDetectionFailedEvent.reason)
}
```