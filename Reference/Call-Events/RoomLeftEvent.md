- [`errorCode: ErrorCode`](#error-code)

\
\
<a name="error-code"></a>

## `errorCode`

### Description

Getter for the `errorCode` field.

### Returns

- [`ErrorCode`](./ErrorCode) - Value of the `errorCode` field containing the information about the status after leaving
  the room.

### Example

```swift
func onRoomLeft(_ roomLeftEvent: RoomLeftEvent) {
    os_log("You have left the room. Status: %s", roomLeftEvent.errorCode.name)
}
```
