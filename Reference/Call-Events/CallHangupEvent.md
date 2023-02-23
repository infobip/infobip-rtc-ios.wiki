- [`errorCode: ErrorCode`](#error-code)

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
