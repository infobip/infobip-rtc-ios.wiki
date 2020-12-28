* [init(token: String, destination: String, callDelegate: CallDelegate)](#init)
\
\
<a name="init"></a>
#### `CallRequest(token, destination, callDelegate)`

### Description
Creates CallRequest instance required for InfobipRTC call methods

### Arguments
* `token: String` - Infobip RTC Auth token
* `destination: String` - Remote user identity to call
* `callDelegate: CallDelegate` - Delegate used for receiving call events

### Example
```
let token = obtainToken()
let callRequest = CallRequest(token, destination: "Alice", callDelegate: self)
```