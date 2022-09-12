- [`errorCode: ErrorCode`](#error-code)

<a name="error-code"></a>

## `errorCode`

### Description

Getter for the `errorCode` field.

### Returns

- [`ErrorCode`](./ErrorCode) - Value of the `errorCode` field that contains the reason why some action during the
  conference call failed with an error.

### Example

```swift
func onError(errorEvent: ErrorEvent) {
    os_log("An error occured: %@", errorEvent.errorCode.description)
}
```
