- [`errorCode: ErrorCode`](#get-error-code)

\
\
<a name="error-code"></a>

## `errorCode`

### Description

Getter for the `errorCode` field.

### Returns

- [`ErrorCode`](./ErrorCode) - Represents the error code that the conference was left with.

### Example

```swift
func onConferenceLeft(_ conferenceLeftEvent: ConferenceLeftEvent) {
    os_log("You left the conference. Status: %@", conferenceLeftEvent.errorCode.name)
}
```
