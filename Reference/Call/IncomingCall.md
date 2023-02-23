## `extends` [`Call`](./Call)

- [`accept()`](#accept)
- [`decline()`](#decline)
- [`decline(_ declineOptions: DeclineOptions)`](#decline-with-options)

\
\
<a name="accept"></a>

## `accept()`

### Description

Accepts an incoming call, which ends up in both parties receiving [`CallEstablishedEvent`](./CallEstablishedEvent), 
after accept is processed by Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
incomingCall.accept()
```

\
\
<a name="decline"></a>

## `decline()`

### Description

Declines the incoming call, which ends up in both parties receiving the [`CallHangupEvent`](./CallHangupEvent), 
after decline is processed by Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
incomingCall.decline()
```

\
\
<a name="decline-with-options"></a>

## `decline(declineOptions)`

### Description

Declines the incoming call, which ends up in both parties receiving the [`CallHangupEvent`](./CallHangupEvent),
after decline is processed by Infobip WebRTC platform. [`DeclineOptions`](./DeclineOptions) give a control over declining 
the call on all devices.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
incomingCall.decline(DeclineOptions(true))
```
