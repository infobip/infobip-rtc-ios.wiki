## `extends` [`Call`](./Call)

- [`options: ViberCallOptions`](#options)
- [`viberCallEventListener: ViberCallEventListener?`](#viber-call-event-listener)

\
\
<a name="options"></a>

## `options`

### Description

Getter for the `options` field.

### Returns

- [`ViberCallOptions`](./ViberCallOptions) - Value of the `options` field representing the call options with which the call was started.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveCall() as? ViberCall {
    let options = call.options
}
```

\
\
<a name="viber-call-event-listener"></a>

## `viberCallEventListener`

### Description

Getter for the `viberCallEventListener` field.

### Returns

- [`ViberCallEventListener`](./ViberCallEventListener) - Value of the `viberCallEventListener` field representing the
  event handler for Viber call events.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveCall() as? ViberCall {
    let viberCallEventListener = call.viberCallEventListener
}
```
