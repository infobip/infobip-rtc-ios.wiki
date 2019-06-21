* [startKeepalivedConnection(token: String, incomingCallDelegate: IncomingCallDelegate)](#startKeepalivedConnection)
* [call(callRequest: CallRequest, [callOptions: CallOptions])](#call)
* [callPhoneNumber(callRequest: CallRequest, [callPhoneNumberOptions: CallPhoneNumberOptions])](#callPhoneNumber)

<a name="call"></a>
## `call(callRequest, [callOptions])`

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
## `callPhoneNumber(callRequest, [callPhoneNumberOptions])`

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
``