- [`errorCode: ErrorCode`](#error-code)
- [`totalMediaStats: TotalMediaStats`](#total-media-stats)

\
\
<a name="error-code"></a>

## `errorCode`

### Description

Getter for the `errorCode` field.

### Returns

- [`ErrorCode`](./ErrorCode) - Value of the `errorCode` field that contains call hangup information.

### Example

```swift
func onHangup(_ callHangupEvent: CallHangupEvent) {
    os_log("Call ended. Status: %@", callHangupEvent.errorCode.name)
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
  stats after hanging up the call.

### Example

```swift
func onHangup(_ callHangupEvent: CallHangupEvent) {
    os_log("Call ended. Total media stats: %@", callHangupEvent.totalMediaStats)
}
```
