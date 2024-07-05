- [`recordingType: RecordingType`](#recording-type)

\
\
<a name="recording-type"></a>

## `recordingType`

### Description

Returns the recording type with which the conference recording was started.

### Returns

- [`RecordingType`](./RecordingType) - Value of the `recordingType` field representing recording type preference.

### Example

```swift
func onConferenceRecordingStarted(_ conferenceRecordingStartedEvent: ConferenceRecordingStartedEvent) {
    os_log("Started conference recording with recording type: %@.", conferenceRecordingStartedEvent.recordingType.stringValue)
}
```

