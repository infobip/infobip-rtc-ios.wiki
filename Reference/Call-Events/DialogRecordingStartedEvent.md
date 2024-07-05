- [`recordingType: RecordingType`](#recording-type)

\
\
<a name="recording-type"></a>

## `recordingType`

### Description

Returns the recording type with which the dialog recording was started.

### Returns

- [`RecordingType`](./RecordingType) - Value of the `recordingType` field representing recording type preference.

### Example

```swift
func onDialogRecordingStarted(_ dialogRecordingStartedEvent: DialogRecordingStartedEvent) {
    os_log("Started dialog recording with recording type: %@.", dialogRecordingStartedEvent.recordingType.stringValue)
}
```

