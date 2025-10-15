- [`onIncomingWebrtcCall(_ incomingWebrtcCallEvent: IncomingWebrtcCallEvent) -> Void`](#on-incoming-webrtc-call)

\
\
<a name="on-incoming-webrtc-call"></a>

## `onIncomingWebrtcCall(incomingWebrtcCallEvent)`

### Description

Method executed once an incoming WebRTC call event is received.

### Arguments

- `incomingWebrtcCallEvent`: [`IncomingWebrtcCallEvent`](./IncomingWebrtcCallEvent) - Event instance which contains 
  incoming WebRTC call and the additional custom data received with the call.

### Returns

- `N/A`

### Example

```swift
class IncomingWebrtcCallAdapter: IncomingCallEventListener {
    func onIncomingWebrtcCall(_ incomingWebrtcCallEvent: IncomingWebrtcCallEvent) {
        let incomingWebrtcCall = incomingWebrtcCallEvent.incomingWebrtcCall
        os_log("Received an incoming WebRTC call from: %s", incomingWebrtcCall.counterpart().identifier())
        incomingWebrtcCall.accept()
    }
}
```