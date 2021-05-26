* [`reason: ErrorCode`](#reason)

<a name="reason"></a>

## `reason`

#### Description

Getter for the `reason` field.

#### Returns

* [`ErrorCode`](./ErrorCode) - Value of the `reason` field that contains the reason why the call failed with an error.

```swift
func onError(_ callErrorEvent: CallErrorEvent) {
    os_log("An error occured: %@", errorEvent.reason.description)
}
```
