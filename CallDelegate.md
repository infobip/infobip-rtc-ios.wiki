* [onEstablished(_ callEstablishedEvent: CallEstablishedEvent)](#onEstablished)
* [onHangup(_ callHangupEvent: CallHangupEvent)](#onHangup)
* [onError(_ callErrorEvent: CallErrorEvent)](#onError)

<a name="onEstablished"></a>
#### `onEstablished(callEstablishedEvent)`

### Description
Delegate function executed when call is established and media is ready.

### Parameters
* `callEstablishedEvent: CallEstablishedEvent`

### Returns
* `none`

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