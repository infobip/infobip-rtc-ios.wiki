* [onEstablished(_ callEstablishedEvent: CallEstablishedEvent)](#onEstablished)
* [onHangup(_ callHangupEvent: CallHangupEvent)](#onHangup)
* [onError(_ callErrorEvent: CallErrorEvent)](#onError)
* [onRinging(_ callRingingEvent: CallRingingEvent)](#onRinging)
* [onEarlyMedia(_ callEarlyMediaEvent: CallEarlyMediaEvent)](#onEarlyMedia)
* [onUpdated(_ callUpdatedEvent: CallUpdatedEvent)](#onUpdated)
\
\
<a name="onEstablished"></a>
#### `onEstablished(callEstablishedEvent)`

### Description
Delegate function executed when call is established and media is ready.

### Parameters
* `callEstablishedEvent: CallEstablishedEvent`

### Returns
* `none`
\
\
<a name="onHangup"></a>
#### `onHangup(callHangupEvent)`

### Description
Delegate function executed when call is finished with hangup.

### Parameters
* `callHangupEvent: CallHangupEvent`

### Returns
* `none`

### Example
```
func onHangup(callHangupEvent: CallHangupEvent) {
    let errorCode = callHangupEvent.errorCode
    os_log("Call ended with: %@, %@", errorCode.name, errorCode.description)
}
```
\
\
<a name="onError"></a>
#### `onError(callErrorEvent)`
### Description
Delegate function executed when call is finished with error.

### Parameters
* `callErrorEvent: CallErrorEvent`

### Returns
* `none`

### Example
```
func onError(callErrorEvent: CallErrorEvent) {
    os_log("Call ended, reason: %@", callErrorEvent.reason)
}
```
\
\
<a name="onRinging"></a>
#### `onRinging(callRingingEvent)`
### Description
Delegate function executed when outgoing call starts ringing at other party's device.

### Parameters
* `callRingingEvent: CallRingingEvent`

### Returns
* `none`

### Example
```
func onRinging(callRingingEvent: CallRingingEvent) {
    os_log("Call is ringing on callee's device!")
}
```
\
\
<a name="onEarlyMedia"></a>
#### `onEarlyMedia(callEarlyMediaEvent)`
### Description
Delegate function executed when there is a ringback tone from the other side. It is used for [*phone number*](./InfobipRTC#callPhoneNumber) calls only.

### Parameters
* `callEarlyMediaEvent: CallEarlyMediaEvent`

### Returns
* `none`

### Example
```
func onEarlyMedia(callEarlyMediaEvent: CallEarlyMediaEvent) {
    os_log("Ringback tone received!")
}
```
\
\
<a name="onUpdated"></a>
#### `onUpdated(callUpdatedEvent)`

### Description
Delegate function executed when call updated event is received.

### Parameters
* `callUpdatedEvent`: [*CallUpdatedEvent*](.CallUpdatedEvent)

### Returns
* `none`
