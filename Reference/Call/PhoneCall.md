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
// Retrieve the active phone call and get the call options
let phoneCall = getInfobipRTCInstance().getActiveCall() as? PhoneCall
let options = phoneCall?.options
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
// Retrieve the active phone call
let phoneCall = getInfobipRTCInstance().getActiveCall() as? PhoneCall

// Set the phone call event listener to be handled by 'self'
phoneCall?.phoneCallEventListener = self

// Get the phone call event listener
let phoneCallEventListener = phoneCall?.phoneCallEventListener
```
