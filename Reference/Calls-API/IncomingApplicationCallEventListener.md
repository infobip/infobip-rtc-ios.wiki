- [`onIncomingApplicationCall(incomingApplicationCallEvent: IncomingApplicationCallEvent) -> Void`](#on-incoming-application-call)
\
\
<a name="on-incoming-application-call"></a>

## `onIncomingApplicationCall(incomingApplicationCallEvent: IncomingApplicationCallEvent)`

### Description

Method executed once an incoming application call event is received.

### Arguments

- `incomingApplicationCallEvent`: [`IncomingApplicationCallEvent`](./IncomingApplicationCallEvent) - Event instance
  which contains incoming application call and custom data with custom additional information received
  with the call.

### Returns

- `none`

### Example

```swift
class IncomingApplicationCallAdapter: IncomingApplicationCallEventListener {
    func onIncomingApplicationCall(incomingApplicationCallEvent: IncomingApplicationCallEvent) {
        let incomingApplicationCall = incomingApplicationCallEvent.incomingApplicationCall
        os_log("Received an incoming application call from: %s", incomingApplicationCall.from)
        incomingApplicationCall.accept()
    }
}
```