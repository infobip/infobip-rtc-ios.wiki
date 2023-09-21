- [`id: String`](#id)
- [`name: String`](#name)
- [`participants: [Participant]`](#participants)

\
\
<a name="id"></a>

## `id`

### Description

Getter for the `id` field.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `id` field representing a unique
  identifier of the rejoined room.

### Example

```swift
func onRoomRejoined(_ roomRejoinedEvent: RoomRejoinedEvent) {
    os_log("You have successfully rejoined the room. Room id is: %d", roomRejoinedEvent.id)
}
```

\
\
<a name="name"></a>

## `name`

### Description

Getter for the `name` field.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `name` field representing the name
  of the rejoined room.

### Example

```swift
func onRoomRejoined(_ roomRejoinedEvent: RoomRejoinedEvent) {
    os_log("You have successfully rejoined the room. Room name is: %d", roomRejoinedEvent.name)
}
```

\
\
<a name="participants"></a>

## `participants`

### Description

Getter for the `participants` field.

### Returns

- [`[Participant]`](./Participant) - Value of the `participants` field representing a list of participants
  already present in the rejoined room call.

### Example

```swift
func onRoomRejoined(_ roomRejoinedEvent: RoomJoinedEvent) {
    os_log("You have successfully rejoined the room. Number of participants is: %d", roomJoinedEvent.participants.count)
}
```
