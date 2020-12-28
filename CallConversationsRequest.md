* [init(token: String, callDelegate: CallDelegate)](#init)
\
\
<a name="init"></a>
#### `CallConversationsRequest(token, callDelegate)`

### Description
Creates CallDynamicDestinationRequest instance required for InfobipRTC call methods

### Arguments
* `token: String` - Infobip RTC Auth token
* `callDelegate: CallDelegate` - Delegate used for receiving call events

### Example
```
let token = obtainToken()
let callConversationsRequest = CallConversationsRequest(token, callDelegate: self)
```