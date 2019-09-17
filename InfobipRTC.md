* [startActiveConnection(token: String, incomingCallDelegate: IncomingCallDelegate)](#startActiveConnection)
* [enablePushNotification(token: String, pushCredentials: PKPushCredentials)](#enablePushNotification)
* [disablePushNotification(token: String)](#disablePushNotification)
* [call(callRequest: CallRequest, [callOptions: CallOptions])](#call)
* [callPhoneNumber(callRequest: CallRequest, [callPhoneNumberOptions: CallPhoneNumberOptions])](#callPhoneNumber)
* [getActiveCall()](#getActiveCall)
* [handleIncomingCall(payload: PKPushPayload, incomingCallDelegate: IncomingCallDelegate)](#handleIncomingCall)

<a name="startActiveConnection"></a>
#### `startActiveConnection(token, incomingCallDelegate)`

### Description
Starts active connection to Infobip RTC platform and keeps it alive for receiving incoming calls. It's recommended to use only on simulator.

### Parameters
* `token: String` - Infobip RTC token used for authentication
* `incomigCallDelegate: IncomingCallDelegate` - Delegate for receiving incoming call events

### Returns
* `none`

### Example
```
let token = obtainToken()
InfobipRTC.startActiveConnection(token, incomingCallDelegate: self)
```

<a name="enablePushNotification"></a>
#### `enablePushNotification(token, pushCredentials)`

### Description
Enable Push Notifications on actual device for receiving incoming call events.

### Parameters
* `token: String` - Infobip RTC token used for authentication
* `pushCredentials: PKPushCredentials` - PushKit Push credentials received upon successful PushKit Push Registry init.
* `applicationId: String?` - Id used as application identifier in case you have multiple applications. If needed, contact your Account Manager.
### Returns
* `none`

### Example
```
func pushRegistry(_ registry: PKPushRegistry, didUpdate pushCredentials: PKPushCredentials, for type: PKPushType) {
    if type == .voIP {
        do {
            let token = obtainToken()
            let applicationId = obtainApplicationId()
            try InfobipRTC.enablePushNotification(token, pushCredentials: pushCredentials, applicationId)
        } catch {
            os_log("Failed to enable push notifications: %@", error.localizedDescription)
        }
    }
}
```

<a name="disablePushNotification"></a>
#### `disablePushNotification(token)`

### Description
Disable Push Notifications for device.

### Parameters
* `token: String` - Infobip RTC token used for authentication

### Returns
* `none`

### Example
```
func pushRegistry(_ registry: PKPushRegistry, didInvalidatePushTokenFor type: PKPushType) {
    if type == .voIP {
        do {
            let token = obtainToken()
            try InfobipRTC.disablePushNotification(token)
        } catch {
            os_log("Failed to disable push notifications.")
        }
    }    
}
```

<a name="call"></a>
#### `call(callRequest, [callOptions])`

### Description
Makes an outgoing call to another user of Infobip's WebRTC platform. Returns instance of `OutgoingCall` class, which can be used to configure call delegate and track status of call.

### Arguments
* `callRequest`: *CallRequest* - Identity of called user, used to sign in to Infobip's WebRTC platform. If user does not exist on platform, call is hang up with proper reason. Must contain only alphanumeric signs.
* `[callOptions=CallOptions()]`: *CallOptions* - Object that contains options used to configure outgoing call. Currently, no call options are supported.

### Returns

[`OutgoingCall`](./OutgoingCall) - Instance of `OutgoingCall`, used to configure call delegate and track status of call.

### Example
```
let token = obtainToken()
let call = infobipRTC.call(CallRequest("Alice", token, callDelegate: self))
```

<a name="callPhoneNumber"></a>
#### `callPhoneNumber(callRequest, [callPhoneNumberOptions])`

### Description
Makes an outgoing call to given phone number (actual phone device, connected to Public Switched Telephone Network, mobile or landline). Returns instance of `OutgoingCall` class, which can be used to configure call delegate and track status of call.

### Arguments

* `callRequest`: *CallRequest* - Phone number in standard international format of called device. If phone number does not exist, call is hang up with proper reason.
* `[callPhoneNumberOptions=CallPhoneNumberOptions()]`: *CallPhoneNumberOptions* - Object that contains options used to configure outgoing call. Currently, only `from` is supported. It is *string*, configures what should appear as caller to calling party, when incoming call is received.

### Returns
[`OutgoingCall`](./OutgoingCall) - Instance of `OutgoingCall`, used to configure call delegate and track status of call.

### Example

```
let token = obtainToken()
let callRequest = CallRequest("41793026727", token, callDelegate: self)
let call = infobipRTC.callPhoneNumber(callRequest, CallPhoneNumberOptions(from: "33755531044"));
```

<a name="getActiveCall"></a>
#### `getActiveCall()`

### Description
Get currently active call if exists.

### Parameters
* `none`

### Returns
* `call: Call` - Currently active call

### Example
```
if let activeCall = InfobipRTC.getActiveCall() {
    activeCall.mute(true)
}
```

<a name="handleIncomingCall"></a>
#### `handleIncomingCall(payload, incomingCallDelegate)`

### Description
Handle received VoIP Push Notification with InfobipRTC in order to receive Incoming Call Event.

### Parameters
* `payload: PKPushPayload` - PushKit Push Notification Payload
* `incomingCallDelegate: IncomingCallDelegate` - Delegate for receiving incoming call event

### Returns
* `none`

### Example
```
func pushRegistry(_ registry: PKPushRegistry, didReceiveIncomingPushWith payload: PKPushPayload, for type: PKPushType) {
    if type == .voIP {
        os_log("Received VoIP Push Notification %@", payload)
        InfobipRTC.handleIncomingCall(payload, incomingCallDelegate: self)
    }
}
```