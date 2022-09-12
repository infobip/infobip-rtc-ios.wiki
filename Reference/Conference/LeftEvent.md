- [`errorCode: ErrorCode`](#error-code)

<a name="error-code"></a>

## `errorCode`

### Description

Getter for the `errorCode` field.

### Returns

- [`ErrorCode`](./ErrorCode) - Value of the `errorCode` field containing the information about the status after leaving
  the conference room.

### Example

```swift
func onLeft(leftEvent: LeftEvent) {
    os_log("You have left the conference. Status: %s", leftEvent.errorCode.name)
}
```
