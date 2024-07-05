- [`id: String`](#id)
- [`name: String`](#name)
- [`participants: [Participant]`](#participants)
- [`recordingType: RecordingType`](#recording-type)

\
\
<a name="id"></a>

## `id`

### Description

Getter for the `id` field.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `id` field representing a unique 
  room call identifier

### Example

```swift
func onRoomJoined(_ roomJoinedEvent: RoomJoinedEvent) {
    os_log("You have joined the room. Room id is: %d", roomJoinedEvent.id)
}
```

\
\
<a name="name"></a>

## `name`

### Description

Getter for the `name` field.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `name` field representing a room 
  name chosen by a room creator.

### Example

```swift
func onRoomJoined(_ roomJoinedEvent: RoomJoinedEvent) {
    os_log("You have joined the room. Room name is: %d", roomJoinedEvent.name)
}
```

\
\
<a name="participants"></a>

## `participants`

### Description

Getter for the `participants` field.

### Returns

- [`[Participant]`](./Participant) - Value of the `participants` field representing a list of endpoints which joined the room.

### Example

```swift
func onRoomJoined(_ roomJoinedEvent: RoomJoinedEvent) {
    os_log("You have joined the room. Number of participants is: %d", roomJoinedEvent.participants.count)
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
func onRoomJoined(_ roomJoinedEvent: RoomJoinedEvent) {
    os_log("Joined room with recording type: %@.", roomJoinedEvent.recordingType.stringValue)
}
```
