- [`errorCode: ErrorCode`](#get-error-code)

\
\
<a name="error-code"></a>

## `errorCode`

### Description

Read-only property representing the `errorCode` field.

### Returns

- [`ErrorCode`](./ErrorCode) - Represents the error code that the dialog was left with.

### Example

```swift
func onDialogLeft(_ dialogLeftEvent: DialogLeftEvent) {
    os_log("You left the dialog. Status: %@", dialogLeftEvent.errorCode.name)
}
```
