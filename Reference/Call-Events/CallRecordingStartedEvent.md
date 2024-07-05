- [`recordingType: RecordingType`](#recording-type)

\
\
<a name="recording-type"></a>

## `recordingType`

### Description

Returns the recording type with which the call recording was started.

### Returns

- [`RecordingType`](./RecordingType) - Value of the `recordingType` field representing recording type preference.

### Example

```swift
func onCallRecordingStarted(_ callRecordingStartedEvent: CallRecordingStartedEvent) {
    os_log("Started call recording with recording type: %@.", callRecordingStartedEvent.recordingType.stringValue)
}
```

