- [`id: String`](#id)
- [`remote: Participant`](#remote)

\
\
<a name="id"></a>

## `id`

### Description

Read-only property that represents the dialog `id`.

### Returns

- `id`: [`String`](https://developer.apple.com/documentation/swift/string) - Represents the id of the dialog that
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

- `remote`: [`Participant`](./Participant) - Represents the remote participant of the dialog,
  for which this event has been received.

### Example

```swift
func onDialogJoined(_ dialogJoinedEvent: DialogJoinedEvent) {
    os_log("The remote participant of the dialog: %@ ", dialogJoinedEvent.remote.endpoint.identifier())
}
```


