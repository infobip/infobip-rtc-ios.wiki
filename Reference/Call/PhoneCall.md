## `extends` [`Call`](./Call)

- [`options: PhoneCallOptions`](#options)
- [`phoneCallEventListener: PhoneCallEventListener?`](#phone-call-event-listener)

\
\
<a name="options"></a>

## `options`

### Description

Getter for the `options` field.

### Returns

- [`PhoneCallOptions`](./PhoneCallOptions) - Value of the `options` field representing the call options which the call
  was started with.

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
