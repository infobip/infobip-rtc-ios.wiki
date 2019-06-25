* [`onIncomingCall(incomingCallEvent: IncomingCallEvent)`](#onIncomingCall)

<a name="onIncomingCall"></a>
#### onIncomingCall(incomingCallEvent)

### Description
Delegate method invoked on incoming call.

### Parameters
* `incomingCallEvent: IncomingCallEvent` - Incoming call event containing call info

### Returns
* `none`

### Example
```
func onIncomingCall(incomingCallEvent: IncomingCallEvent) {
    let incomingCall = incomingCallEvent.incomingCall
    incomingCall.accept()
}
```