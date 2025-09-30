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
// Retrieve the active viber call and get the call options
let viberCall = getInfobipRTCInstance().getActiveCall() as? ViberCall
let options = viberCall?.options
```

\
\
<a name="viber-call-event-listener"></a>

## `viberCallEventListener`

### Description

Writable property representing the [event handler](./ViberCallEventListener) for Viber call events.

### Example

```swift
// Retrieve the active viber call
let viberCall = getInfobipRTCInstance().getActiveCall() as? ViberCall

// Set the viber call event listener to be handled by 'self'
viberCall?.viberCallEventListener = self

// Get the viber call event listener
let viberCallEventListener = viberCall?.viberCallEventListener
```
