## `extends` [`Call`](./Call)

- [`options: PhoneCallOptions`](#options)
- [`phoneCallEventListener: PhoneCallEventListener?`](#phone-call-event-listener)

\
\
<a name="options"></a>

## `options`

### Description

Read-only property representing the [call options](./PhoneCallOptions) with which the call was started.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveCall() as? PhoneCall {
    let options = call.options
}
```

\
\
<a name="phone-call-event-listener"></a>

## `phoneCallEventListener`

### Description

Getter and setter for the `phoneCallEventListener` field.

### Returns

- [`PhoneCallEventListener`](./PhoneCallEventListener) - Value of the `phoneCallEventListener` field representing the
  event handler for phone call events.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveCall() as? PhoneCall {
    call.phoneCallEventListener = self // Setter
    let phoneCallEventListener = call.phoneCallEventListener // Getter
}
```
