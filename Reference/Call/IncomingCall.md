- [`accept()`](#accept)
- [`accept(_ callOptions: CallOptions)`](#accept-with-options)
- [`decline()`](#decline)

<a name="accept"></a>

## `accept()`

### Description

Accepts an incoming call, which ends up in both parties receiving `established` event, after accept is processed by
Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `none`

### Example

```swift
incomingCall.accept()
```

<a name="accept-with-options"></a>

## `accept(_ callOptions)`

### Description

Accepts the incoming call with additional call options, which ends up in both parties receiving the `established` event,
after accept is processed by Infobip WebRTC platform.

### Arguments

- `callOptions`: [`CallOptions`](./CallOptions) - Call options to be used when accepting an incoming call.

### Returns

- `none`

### Example

```swift
let callOptions = CallOptions(video: true)
incomingCall.accept(callOptions)
```

<a name="decline"></a>

## `decline()`

### Description

Declines the incoming call, which ends up in both parties receiving the `hangup` event, after decline is processed by
Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `none`

### Example

```swift
incomingCall.decline()
```
