* [enablePushNotification(token: String, pushCredentials: PKPushCredentials, debug: Bool)](#enablePushNotification)
* [enablePushNotification(token: String, pushCredentials: PKPushCredentials, debug: Bool, completionHandler: (EnablePushNotificationResult) -> Void)](#enablePushNotificationWithCallback)
* [disablePushNotification(token: String)](#disablePushNotification)
* [call(callRequest: CallRequest, [callOptions: CallOptions])](#call)
* [callPhoneNumber(callRequest: CallRequest, [callPhoneNumberOptions: CallPhoneNumberOptions])](#callPhoneNumber)
* [callSIP(callRequest: CallRequest, [callPhoneNumberOptions: CallPhoneNumberOptions])](#callSIP)
* [callDynamicDestination(callDynamicDestinationRequest: CallDynamicDestinationRequest, [callOptions: CallOptions])](#callDynamicDestination)
* [callConversations(callConversationsRequest: CallConversationsRequest, [callOptions: CallOptions])](#callConversations)
* [getActiveCall()](#getActiveCall)
* [isIncomingCall(payload: PKPushPayload)](#isIncomingCall)
* [handleIncomingCall(payload: PKPushPayload)](#handleIncomingCall)
* [joinConference(conferenceRequest: ConferenceRequest)](#joinConference)
\
\
<a name="enablePushNotification"></a>
#### `enablePushNotification(token, pushCredentials, debug)`

### Description
Enable Push Notifications on an actual device for receiving incoming call events.

### Parameters
* `token: String` - Infobip RTC token used for authentication
* `pushCredentials: PKPushCredentials` - PushKit Push credentials received upon successful PushKit Push Registry init.
* `debug: Bool` - Used to distinguish Push Notifications environments(sandbox, production). Default false.
### Returns
* `none`

### Example
```
func pushRegistry(_ registry: PKPushRegistry, didUpdate pushCredentials: PKPushCredentials, for type: PKPushType) {
    if type == .voIP {
        do {
            let token = obtainToken(
            #if DEBUG
                try InfobipRTC.enablePushNotification(token, pushCredentials: pushCredentials, debug: true)
            #else
                try InfobipRTC.enablePushNotification(token, pushCredentials: pushCredentials)
            #endif
        } catch {
            os_log("Failed to enable push notifications: %@", error.localizedDescription)
        }
    }
}
```
\
\
<a name="enablePushNotificationWithCallback"></a>
#### `enablePushNotification(token, pushCredentials, debug, completionHandler)`

### Description
Enable Push Notifications on an actual device for receiving incoming call events with completion handler receiving info about success or failure.

### Parameters
* `token: String` - Infobip RTC token used for authentication
* `pushCredentials: PKPushCredentials` - PushKit Push credentials received upon successful PushKit Push Registry init.
* `debug: Bool` - Used to distinguish Push Notifications environments(sandbox, production). Default false.
* `completionHandler: (EnablePushNotificationResult) -> Void` - completion handler for [EnablePushNotificationResult](./EnablePushNotificationResult)
### Returns
* `none`

### Example
```
func pushRegistry(_ registry: PKPushRegistry, didUpdate pushCredentials: PKPushCredentials, for type: PKPushType) {
    if type == .voIP {
        let token = obtainToken()
        let debug = isDebug()
        InfobipRTC.enablePushNotification(token, pushCredentials: pushCredentials, debug: debug) { result in
            if result.status == .SUCCESS {
                os_log("Successfully registered for push notifications.")
            } else {
                os_log("Failed to register for push notifications: %@", result.message)
            }
        }
    }
}
```
\
\
<a name="disablePushNotification"></a>
#### `disablePushNotification(token)`

### Description
Disable Push Notifications for the device.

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
\
\
<a name="call"></a>
#### `call(callRequest, [callOptions])`

### Description
Makes an outgoing call to another user of Infobip's WebRTC platform. Returns instance of `OutgoingCall` class, which can be used to configure call delegate and track status of call.

### Arguments
* `callRequest`: *CallRequest* - Identity of called user, used to sign in to Infobip's WebRTC platform. If the user does not exist on our platform, call is hung up with proper reason. Must contain only alphanumeric signs.
* `[callOptions=CallOptions()]`: *CallOptions* - Object that contains options used to configure outgoing call. Currently, no call options are supported.

### Returns
[`OutgoingCall`](./OutgoingCall) - Instance of `OutgoingCall`, used to configure call delegate and track status of call.

### Example
```
let token = obtainToken()
let call = infobipRTC.call(CallRequest("Alice", token, callDelegate: self))
```
\
\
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
\
\
<a name="callSIP"></a>
#### `callSIP(callRequest)`

### Description
Makes an outgoing call to a SIP server. Pre-requisite is setting up your SIP host on our platform (contact your account manager for this). After the setup is completed, you can use this method.  
  
### Arguments
* [`CallRequest`](./CallRequest) - Instance of `CallRequest`, that consist destination, token and call delegate for receiving call events.

### Returns
[`OutgoingCall`](./OutgoingCall) - Instance of `OutgoingCall`, used to configure call delegate and track status of call.

### Example
```
let token = obtainToken()
let callRequest = CallRequest("41793026727", token, callDelegate: self)
let call = infobipRTC.callSip(callRequest);
```
\
\
<a name="callDynamicDestination"></a>
#### `callDynamicDestination(callDynamicDestinationRequest, [callOptions])`

### Description

Makes an outgoing call to destination specified by client-defined API. Pre-requisite is setting up your API URL on our platform (contact your account manager for this). After the setup is completed, you can use this method. Before actual call is made, we will call your API to resolve destination (and source number to be sent to destination). Also, you can control whether call will be placed to another WebRTC user or to actual phone number.  
  
Request that is being sent to your API will have JSON body with three fields, `source` - original identity of user that is making call and `customData` - JSON serialized object that is set in the optional parameter in this function. Also, `Authorization` header will be sent, if Basic auth is configured with your account manager.  
Request example:  
```
POST example.com/webrtc HTTP/1.1
Authorization:  Basic QWxpY2U6QWxpY2U=

{
  "source": "Alice",
  "customData": {
    "myUserId": "MyAlice"
  }
}
```
  
In response, we expect `Content-Type` header to be present with `application/json` value, and JSON body with `action`, `source` and `destination` fields present as `string`s.  
`action` should contain one of two values; `call` meaning we should place call to another WebRTC user, `call_phone_number` meaning we should place call to actual phone number.  
`source` should contain value that we will display as caller when placing a call.
`destination` should contain an actual destination where you want the call to be placed.  
Response example:  
```
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8

{
  "action": "call_phone_number",
  "source": "33712345678",
  "destination": "41793026727"
}
```
  
Returns instance of `OutgoingCall` class, which can be used to configure call events, and track status of call.

### Arguments
* `callDynamicDestinationRequest`: *CallDynamicDestinationRequest* - Instance of `CallDynamicDestinationRequest`, that consist token and call delegate for receiving call events.
* `[callOptions=CallOptions()]`: *CallOptions* - Object that contains options used to configure outgoing call.
### Returns
[`OutgoingCall`](./OutgoingCall) - Instance of `OutgoingCall`, used to configure call delegate and track status of call.

### Example
```
let token = obtainToken()
let callDynamicDestinationRequest = CallDynamicDestinationRequest(token, callDelegate: self)
let call = infobipRTC.callDynamicDestination(callDynamicDestinationRequest);
```
\
\
<a name="callConversations"></a>
#### `callConversations(callConversationsRequest, [callOptions])`

### Description
Makes an outgoing call to Infobip Conversations platform. Returns instance of `OutgoingCall` class, which can be used to configure call delegate and track status of call.

### Arguments
* `callConversationsRequest`: *CallConversationsRequest* - Instance of `CallConversationsRequest`, that consist token and call delegate for receiving call events.
* `[callOptions=CallOptions()]`: *CallOptions* - Object that contains options used to configure outgoing call.

### Returns
[`OutgoingCall`](./OutgoingCall) - Instance of `OutgoingCall`, used to configure call delegate and track status of call.

### Example
```
let token = obtainToken()
let callConversationsRequest = CallConversationsRequest(token, callDelegate: self)
let call = infobipRTC.callConversations(callConversationsRequest)
```
\
\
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
\
\
<a name="isIncomingCall"></a>
#### `isIncomingCall(payload)`

### Description
Check if received VoIP Push Notification is Incoming Call.

### Parameters
* `payload: PKPushPayload` - PushKit Push Notification Payload

### Returns
* `Bool` - true if Push Notification contains Incoming Call Data, else false.

### Example
```
func pushRegistry(_ registry: PKPushRegistry, didReceiveIncomingPushWith payload: PKPushPayload, for type: PKPushType) {
    if InfobipRTC.isIncomingCall(payload) {
        InfobipRTC.handleIncomingCall(payload)
    }
}
```
\
\
<a name="handleIncomingCall"></a>
#### `handleIncomingCall(payload)`

### Description
Handle received VoIP Push Notification with InfobipRTC in order to receive Incoming Call.

### Parameters
* `payload: PKPushPayload` - PushKit Push Notification Payload

### Returns
* `IncomingCall?` - Incoming call if any or nil

### Example
```
func pushRegistry(_ registry: PKPushRegistry, didReceiveIncomingPushWith payload: PKPushPayload, for type: PKPushType) {
    if type == .voIP {
        os_log("Received VoIP Push Notification %@", payload)
        if let incomingCall = InfobipRTC.handleIncomingCall(payload) {
            ...
        }
    }
}
```
\
\
<a name="joinConference"></a>
#### `joinConference(conferenceRequest: ConferenceRequest)`

### Description
Joins a conference call, where user might be alone or with other participants that are in the same conference room.
The conference call will start as soon as at least one participant joins.

### Parameters
* `conferenceRequest`: [*ConferenceRequest*](./ConferenceRequest) - Conference data used to configure the conference.

### Returns
[`Conference`](./Conference) - Instance of `Conference`, which can be used to track the status of your conference call, and do some actions (mute, leave...).

### Example
```
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, conferenceId: "conference-demo", conferenceDelegate: self)
let conference = InfobipRTC.joinConference(conferenceRequest)
os_log("Conference ID: %@", conference.id())
```
