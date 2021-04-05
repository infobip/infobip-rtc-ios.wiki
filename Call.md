* [`delegate: CallDelegate?`](#delegate)
* [`networkQualityDelegate: NetworkQualityDelegate?`](#networkQualityDelegate)
* [`status: CallStatus`](#status)
* [`options: CallOptions`](#options)
* [`id(): String`](#id)
* [`correlationId(): String`](#correlationId)
* [`recordingOptions(): RecordingOptions`](#recordingOptions)
* [`source()`](#source)
* [`destination()`](#destination)
* [`startTime(): Date?`](#startTime)
* [`endTime(): Date?`](#endTime)
* [`establishTime(): Date?`](#establishTime)
* [`hangup()`](#hangup)
* [`mute(mute: Bool)`](#mute)
* [`sendDTMF(dtmf: String)`](#sendDTMF)
* [`speakerphone(speakerphone: Bool)`](#speakerphone)
* [`muted(): Bool`](#muted)
* [`speakerphone(): Bool`](#isSpeakerphone)
* [`duration(): Int`](#duration)
* [`hasLocalVideo(): Bool`](#hasLocalVideo)
* [`hasRemoteVideo(): Bool`](#hasRemoteVideo)
* [`localVideo(localVideo: Bool)`](#localVideo)
* [`screenShare(screenShare: Bool)`](#screenShare)
* [`hasScreenShare(): Bool`](#hasScreenShare)
* [`cameraOrientation(cameraOrientation: CameraOrientation, completionHandler: (VideoTrack?) -> Void)`](#setCameraOrientation)
* [`cameraOrientation(): CameraOrientation`](#getCameraOrientation)
\
\
<a name="delegate"></a>
#### `delegate: CallDelegate?`
### Description
Configures delegate for call events. 

### Example
```
func onIncomingCall(incomingCallEvent: IncomingCallEvent) {
    let incomingCall = incomingCallEvent.incomingCall
    incomingCall.delegate = self
}
```
\
\
<a name="networkQualityDelegate"></a>
#### `networkQualityDelegate: NetworkQualityDelegate?`
### Description
Configures a delegate for network quality events. 

### Example
```
let call = InfobipRTC.getActiveCall()
call.networkQualityDelegate = self
```
\
\
<a name="status"></a>
#### `status`
### Description
Check call status anytime

### Returns
`CallStatus`

### Example
```
let status = outgoingCall.status
```
\
\
<a name="options"></a>
#### `options`
### Description
Getter for call options

### Returns
* [`CallOptions`](.CallOptions)

### Example
```
let options = outgoingCall.options
```
\
\
<a name="id"></a>
## `id()`

### Description
Returns ID of a call, unique identifier for every call on Infobip RTC platform.

### Arguments
none

### Returns
[`String`](https://developer.apple.com/documentation/swift/string) - Call ID.

### Example
```
let token = obtainToken()
let call = infobipRTC.call(CallRequest("alice", token, callDelegate: self))
os_log("Call ID: %@", call.id())
```
\
\
<a name="correlationId"></a>
## `correlationId()`

### Description
Returns unique conversation identifier shared for every call leg included in single conversation.

### Arguments
none

### Returns
[`String`](https://developer.apple.com/documentation/swift/string) - Correlation ID.

### Example
```
let token = obtainToken()
let call = infobipRTC.call(CallRequest("alice", token, callDelegate: self))
os_log("CorrelationId ID: %@", call.correlationId())
```
\
\
<a name="recordingOptions"></a>
## `recordingOptions(): RecordingOptions`

### Description
Returns call recording options indicating whether audio and / or video stream is being recorded.

### Arguments
none

### Returns
[`RecordingOptions`](./RecordingOptions) - Recording options.

### Example
```
let call = InfobipRTC.getActiveCall();
let recordingOptions = call.recordingOptions();
os_log("Call audio stream recorded: %@, video stream recored: %@", recordingOptions.audio, recordingOptions.video)5
```
\
\
<a name="source"></a>
#### `source`
### Description
Returns User who made the call.

### Arguments
none

### Returns
`User`

### Example
```
let source = outgoingCall.source()
```
\
\
<a name="destination"></a>
#### `destination`
### Description
Returns destination User which was called.

### Arguments
none

### Returns
`User`

### Example
```
let destination = outgoingCall.destination()
```
\
\
<a name="startTime"></a>
## `startTime()`

### Description
Returns time when the call started (but not yet established). Initially, startTime is `nil`.

### Arguments
none

### Returns
[`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call started

### Example
```
let token = obtainToken()
let call = infobipRTC.call(CallRequest("alice", token, callDelegate: self))
os_log("Start time: %@", call.startTime())
```
\
\
<a name="endTime"></a>
## `endTime()`

### Description
Returns time when the call finished. Initially, endTime is `nil`.

### Arguments
none

### Returns
[`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call finished

### Example
```
let token = obtainToken()
let call = infobipRTC.call(CallRequest("alice", token, callDelegate: self))

func onHangup(_ event: CallHangupEvent) {
	os_log("Call finished at: %@", call.endTime())
}
```
\
\
<a name="establishTime"></a>
## `establishTime()`

### Description
Returns time when the call was established. Initially, establishTime is `nil`.
	
### Arguments
none

### Returns
[`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call was established

### Example
```
let call = infobipRTC.getActiveCall()
os_log("Establish time: %@", call.establishTime())
```
\
\
<a name="hangup"></a>
#### `hangup()`

### Description
Hangs up call, which ends up in both parties receiving hangup event, after the hangup is processed by Infobip WebRTC platform.

### Arguments
none

### Returns
none

### Example
```
let token = obtainToken()
let outgoingCall = InfobipRTC.call(CallOptions(token, destination: User("Alice", "Alice Jones"), callDelegate: self))
call.hangup()
```
\
\
<a name="mute"></a>
#### `mute(mute)`

### Description
Toggles mute option.

### Arguments
`mute`: *Bool* - Whether call should be muted after action or not.

### Returns
none

### Example
```
outgoingCall.mute(true)
```
\
\
<a name="sendDTMF"></a>
#### `sendDTMF(dtmf) -> Bool`

### Description
Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments
* `dtmf`: *String* - One of the allowed DTMF characters (digits from `0` to `9`, `*` and `#`).

### Returns
Bool - true if action succeeded or false otherwise

### Example
```
outgoingCall.sendDTMF("9")
```
\
\
<a name="speakerphone"></a>
#### `speakerphone(speakerphone)`

### Description
Toggles whether sound should be played on the speakerphone or not. When call is started, it is disabled by default.

### Arguments
`speakerphone`: *Bool* - Whether sound should be played on the speakerphone or not.

### Returns
none

### Example
```
outgoingCall.speakerphone(true)
```
\
\
<a name="muted"></a>
## `muted()`

### Description
Returns information whether audio is muted or not.

### Arguments
none

### Returns
[`Bool`](https://developer.apple.com/documentation/swift/bool) - Is audio muted

### Example
```
let call = InfobipRTC.getActiveCall()
os_log("Call %@ muted", call.muted() ? "is" : "is not")
```
\
\
<a name="isSpeakerphone"></a>
## `speakerphone()`

### Description
Returns information whether speakerphone is enabled or not.

### Arguments
none

### Returns
[`Bool`](c) - Is speakerphone on

### Example
```
let call = InfobipRTC.getActiveCall()
os_log("Speakerphone %@", call.speakerphone() ? "is ON" : "is OFF")
```
\
\
<a name="duration"></a>
## `duration()`

### Description
Returns call duration in seconds calculated from the time call was established. Initially, duration is `0`.

### Arguments
none

### Returns
[`Int`](https://developer.apple.com/documentation/swift/int) - Call duration

### Example
```
let call = InfobipRTC.getActiveCall()
os_log("Call duration in seconds: %@", call.duration())
```
\
\
<a name="hasLocalVideo"></a>
## `hasLocalVideo()`

### Description
Returns information whether the current call has local video or not.

### Arguments
none

### Returns
[`Bool`](https://developer.apple.com/documentation/swift/bool) - Call has local video

### Example
```
let call = InfobipRTC.getActiveCall()
os_log("Call has local video: %@", call.hasLocalVideo())
```
\
\
<a name="hasRemoteVideo"></a>
## `hasRemoteVideo()`

### Description
Returns information whether the current call has remote video or not.

### Arguments
none

### Returns
[`Bool`](https://developer.apple.com/documentation/swift/bool) - Call has remote video

### Example
```
let call = InfobipRTC.getActiveCall()
os_log("Call has remote video: %@", call.hasRemoteVideo())
```
\
\
<a name="localVideo"></a>
## `localVideo(localVideo: Bool)`

### Description
Toggles whether local video should be enabled or not. For video calls it is enabled by default.

### Arguments
`localVideo`: *Bool* - Whether local video should be enabled or not.

### Returns
none

### Example
```
let call = InfobipRTC.getActiveCall()
call.localVideo(true) // Start sending local video stream to remote peer
```
\
\
<a name="screenShare"></a>
## `screenShare(screenShare: Bool)`

### Description
Starts or stops screen sharing with the remote peer. Needs to be called after CallEstablishedEvent is received.

### Arguments
[`Bool`](https://developer.apple.com/documentation/swift/bool) - Start sharing screen if true, else false.

### Returns
none

### Example
```
let call = InfobipRTC.getActiveCall()
call.screenShare(true)
```
\
\
<a name="hasScreenShare"></a>
## `hasScreenShare(): Bool`

### Description
Returns *true* if screen is being shared with remote peer, else *false*.

### Arguments
none

### Returns
[`Bool`](https://developer.apple.com/documentation/swift/bool) - Whether screen is being shared with remote peer or not

### Example
```
let call = InfobipRTC.getActiveCall();
os_log("Screen is shared with remote peer: %@", call.hasScreenShare())
```
\
\
<a name="setCameraOrientation"></a>
## `cameraOrientation(cameraOrientation: CameraOrientation, completionHandler: (VideoTrack?) -> Void)`

### Description
Change local video orientation.

### Arguments
* `cameraOrientation`: [*CameraOrientation*](./CameraOrientation) - Camera orientation.
* `completionHandler`: *(VideoTrack?) -> Void* - completion handler called if camera flip succeeded, takes new local video track as parameter.

### Returns
none

### Example
```
let call = InfobipRTC.getActiveCall()
call.cameraOrientation(.front) { localVideoTrack in
	localVideoTrack?.addRenderer(self.localVideoView)
}
```
\
\
<a name="getCameraOrientation"></a>
## `cameraOrientation(): CameraOrientation`

### Description
Get current camera orientation.

### Arguments
none

### Returns

[`CameraOrientation`](./CameraOrientation) - Camera orientation.

### Example
```
let call = InfobipRTC.getActiveCall()
os_log("Active camera orientation: %@", call.cameraOrientation() == .front ? "front" : "back")
```