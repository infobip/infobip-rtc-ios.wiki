## `extends` [`Call`](./Call)

- [`options: ViberCallOptions`](#options)
- [`viberCallEventListener: ViberCallEventListener?`](#viber-call-event-listener)

\
\
<a name="options"></a>

## `options`

### Description

Read-only property representing the [call options](./ViberCallOptions) with which the call was started.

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

Writable property representing the
[event handler](./ViberCallEventListener) for Viber call events.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveCall() as? ViberCall {
    let viberCallEventListener = call.viberCallEventListener
}
```
