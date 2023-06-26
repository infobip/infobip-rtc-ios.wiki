- [`errorCode: ErrorCode`](#error-code)
- [`totalMediaStats: TotalMediaStats`](#total-media-stats)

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

\
\
<a name="total-media-stats"></a>

## `totalMediaStats`

### Description

Getter for the `totalMediaStats` field.

### Returns

- [`TotalMediaStats`](./TotalMediaStats) - Value of the `totalMediaStats` field that contains summary of the total media 
  stats after leaving the room.

### Example

```swift
func onRoomLeft(_ roomLeftEvent: RoomLeftEvent) {
    os_log("You have left the room. Total media stats:  %s", roomLeftEvent.totalMediaStats)
}
```
