- [`id: String`](#id)
- [`remote: Participant`](#remote)
- [`recordingType: RecordingType`](#recording-type)

\
\
<a name="id"></a>

## `id`

### Description

Read-only property that represents the dialog `id`.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Represents the id of the dialog that
  was joined, for which this event has been received.

### Example

```swift
func onDialogJoined(_ dialogJoinedEvent: DialogJoinedEvent) {
    os_log("The id of the dialog is %@.", dialogJoinedEvent.id)
}
```

\
\
<a name="remote"></a>

## `remote`

### Description

Read-only property that represents the `remote` participant of the dialog.

### Returns

- [`Participant`](./Participant) - Represents the remote participant of the dialog,
  for which this event has been received.

### Example

```swift
func onDialogJoined(_ dialogJoinedEvent: DialogJoinedEvent) {
    os_log("The remote participant of the dialog: %@ ", dialogJoinedEvent.remote.endpoint.identifier())
}
```

\
\
<a name="recording-type"></a>

## `recordingType`

### Description

Getter for the `recordingType` field.

### Returns

- [`RecordingType`](./RecordingType) - Value of the `recordingType` field representing recording type preference.

### Example

```swift
func onDialogJoined(_ dialogJoinedEvent: DialogJoinedEvent) {
    os_log("Joined dialog with recording type: %@.", dialogJoinedEvent.recordingType.stringValue)
}
```
