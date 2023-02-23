## `extends` [`WebrtcCall`](./WebrtcCall), [`IncomingCall`](./IncomingCall)

- [`accept(_ webrtcCallOptions: WebrtcCallOptions)`](#accept-with-options)

\
\
<a name="accept-with-options"></a>

## `accept(webrtcCallOptions)`

### Description

Accepts an incoming WebRTC call, which ends up in both parties receiving [`CallEstablishedEvent`](./CallEstablishedEvent), 
after accept is processed by Infobip WebRTC platform. This method overrides call options and lets you accept call with 
different ones.

### Arguments

- `webrtcCallOptions`: [`WebrtcCallOptions`](./WebrtcCallOptions) - Optional additional options to accept an incoming 
  call with.

### Returns

- `N/A`

### Example

```swift
let webrtcCallOptions = WebrtcCallOptions(video: false)
incomingCall.accept(webrtcCallOptions)
```