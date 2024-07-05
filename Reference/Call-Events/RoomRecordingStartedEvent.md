- [`recordingType: RecordingType`](#recording-type)

\
\
<a name="recording-type"></a>

## `recordingType`

### Description

Returns the recording type with which the Room recording was started.

### Returns

- [`RecordingType`](./RecordingType) - Value of the `recordingType` field representing recording type preference.

### Example

```swift
func onRoomRecordingStarted(_ roomRecordingStartedEvent: RoomRecordingStartedEvent) {
    os_log("Started Room recording with recording type: %@.", roomRecordingStartedEvent.recordingType.stringValue)
}
```

