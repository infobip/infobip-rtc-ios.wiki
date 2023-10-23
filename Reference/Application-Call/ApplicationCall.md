- [`applicationCallEventListener: ApplicationCallEventListener?`](#application-call-event-listener)
- [`networkQualityEventListener: NetworkQualityEventListener?`](#network-quality-event-listener)
- [`participantNetworkQualityEventListener: ParticipantNetworkQualityEventListener?`](#participant-network-quality-event-listener)
- [`reconnectHandler: ReconnectHandler?`](#reconnect-handler)
- [`audioDeviceManager: AudioDeviceManager`](#audio-device-manager)
- [`options: ApplicationCallOptions`](#options)
- [`status: CallStatus`](#status)
- [`id() -> String`](#id)
- [`customData() -> CustomData`](#custom-data)
- [`duration() -> Int`](#duration)
- [`startTime() -> Date?`](#start-time)
- [`establishTime() -> Date?`](#establish-time)
- [`endTime() -> Date?`](#end-time)
- [`applicationId() -> String`](#application-id)
- [`participants() -> [Participant]`](#participants)
- [`remoteVideos() -> [String:RemoteVideo]`](#remote-videos)
- [`mute(_ shouldMute: Bool) throws -> Void`](#mute)
- [`muted() -> Bool`](#muted)
- [`speakerphone(_ speakerphone: Bool, _ completionHandler: @escaping (Error?) -> Void)`](#set-speakerphone)
- [`speakerphone() -> Bool`](#get-speakerphone)
- [`sendDTMF(_ dtmf: String) throws -> Void`](#send-dtmf)
- [`cameraVideo(cameraVideo: Bool) throws -> Void`](#camera-video)
- [`hasCameraVideo() -> Bool`](#has-camera-video)
- [`screenShare(screenShare: Bool) throws -> Void`](#screen-share)
- [`hasScreenShare() -> Bool`](#has-screen-share)
- [`localCameraTrack() -> VideoTrack?`](#local-camera-track)
- [`localScreenShareTrack() -> VideoTrack?`](#local-screen-share-track)
- [`cameraOrientation(_ cameraOrientation: CameraOrientation) -> Void`](#set-camera-orientation)
- [`cameraOrientation() -> CameraOrientation`](#get-camera-orientation)
- [`pauseIncomingVideo() throws -> Void`](#pause-incoming-video)
- [`resumeIncomingVideo() throws -> Void`](#resume-incoming-video)
- [`lowDataMode(_ enabled: Bool) -> Void`](#low-data-mode)
- [`dataChannel() -> DataChannel?`](#get-data-channel)
- [`hangup()`](#hangup)

\
\
<a name="application-call-event-listener"></a>

## `applicationCallEventListener`

### Description

Writable property representing the [call event listener](./ApplicationCallEventListener) which will receive application
call events.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
let applicationCallEventListener = applicationCall.applicationCallEventListener
```

\
\
<a name="network-quality-event-listener"></a>

## `networkQualityEventListener`

### Description

Writable property representing the [event listener](./NetworkQualityEventListener) for local network quality events.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.networkQualityEventListener = self
```

\
\
<a name="participant-network-quality-event-listener"></a>

## `participantNetworkQualityEventListener`

### Description

Writable property representing the [event listener](./ParticipantNetworkQualityEventListener) for other participant's
network quality events.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.participantNetworkQualityEventListener = self
```

\
\
<a name="reconnect-handler"></a>

## `reconnectHandler`

### Description

Writable property representing the [`ReconnectHandler`](./ReconnectHandler). If you want to
receive [`CallReconnectingEvent`](./CallReconnectingEvent) and [`CallReconnectedEvent`](./CallReconnectedEvent), you
**must** set this property with your custom implementation of the [`ReconnectHandler`](./ReconnectHandler).

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
let reconnectHandler = applicationCall.reconnectHandler
```

\
\
<a name="audio-device-manager"></a>

## `audioDeviceManager`

### Description

Read-only property representing the [audio device manager](./AudioDeviceManager) which is responsible for
handling audio devices during the call.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let applicationCall = infobipRTC.getActiveApplicationCall() {
  let audioDeviceManager = applicationCall.audioDeviceManager
}
```

\
\
<a name="options"></a>

## `options`

### Description

Read-only property representing the [call options](./ApplicationCallOptions) which the call was started with.

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
let options = applicationCall.options
```

\
\
<a name="status"></a>

## `status`

### Description

Read-only property representing the [status](./CallStatus) of the call.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
os_log("Call status: %s", applicationCall.status)
```

\
\
<a name="id"></a>

## `id()`

### Description

Returns a unique call identifier.

### Arguments

- `none`

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Call ID.

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: self)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
os_log("Call ID: %s", applicationCall.id())
```

\
\
<a name="custom-data"></a>

## `customData()`

### Description

Read-only property containing custom data. The value is defined as an object of key-value string pairs.

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: self)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
...
os_log("Custom data: %d", applicationCall.customData())
```

\
\
<a name="duration"></a>

## `duration()`

### Description

Returns call duration in seconds calculated from the time call was established. Initially, duration is `0`.

### Arguments

- `none`

### Returns

- [`Int`](https://developer.apple.com/documentation/swift/int) - Call duration

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: self)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
...
func onHangup(_ callHangupEvent: CallHangupEvent) {
  os_log("Call duration: %d", applicationCall.duration())
}
```

\
\
<a name="start-time"></a>

## `startTime()`

### Description

Returns time when the call started (but has not been established yet).

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call was initiated

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: self)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
os_log("Start time: %@", applicationCall.startTime())
```

\
\
<a name="establish-time"></a>

## `establishTime()`

### Description

Returns time when the call was established. Initially, establishTime is `nil`.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call was established

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: self)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
...
func onEstablished(_ callEstablishedEvent: CallEstablishedEvent) {
  os_log("Establish time: %@", applicationCall.establishTime())
}
```

\
\
<a name="end-time"></a>

## `endTime()`

### Description

Returns time when the call finished. Initially, endTime is `nil`.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call finished

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: self)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
...
func onHangup(_ callHangupEvent: CallHangupEvent) {
  os_log("Call finished at: %@", applicationCall.endTime())
}
```

\
\
<a name="application-id"></a>

## `applicationId()`

### Description

Returns a unique application identifier associated with your backend application.

### Arguments

- `none`

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Application ID.

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: self)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
os_log("Call ID: %s", applicationCall.applicationId())
```

\
\
<a name="participants"></a>

## `participants()`

### Description

Returns the list of participants currently connected with this application call.

### Arguments

- `none`

### Returns

- [`[Participant]`](./Participant) - List of participants.

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: self)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
for (_, value) in applicationCall.participants() {
    os_log("Participant name: %s", value.endpoint.displayIdentifier)
}
```

\
\
<a name="remote-videos"></a>

## `remoteVideos()`

### Description

Returns a list of participant's camera videos and screen shares.

### Arguments

- `none`

### Returns

- `[String:RemoteVideo]` - List of participant's camera videos and screen shares.
  Can be accessed by participant identifier.

\
\
<a name="mute"></a>

## `mute(shouldMute)`

### Description

Toggles mute option.

### Arguments

- `shouldMute`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Whether call should be muted after
  action or not.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.mute(true)
```

\
\
<a name="muted"></a>

## `muted()`

### Description

Returns information whether audio is muted or not.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Is audio muted

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
// toggle audio depending on the current state
applicationCall.mute(!applicationCall.muted())
```

\
\
<a name="set-speakerphone"></a>

## `speakerphone(speakerphone, completionHandler)`

### Description

Toggles whether sound should be played on the speakerphone or not. When call is started, it is disabled by default.

### Arguments

- `speakerphone`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio should be played
  on speakerphone, otherwise `false`.
- `completionHandler`: `(Error?) -> Void` - Completion handler receiving error if setting speakerphone fails

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.speakerphone(true) { error in
    if let error = error {
        print("An error has occurred: \(e.description)")
    }
}
```

\
\
<a name="get-speakerphone"></a>

## `speakerphone()`

### Description

Returns information whether speakerphone is enabled or not.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Is speakerphone on

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.speakerphone(!applicationCall.speakerphone())
```

\
\
<a name="send-dtmf"></a>

## `sendDTMF(dtmf)`

### Description

Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments

- `dtmf`: [`String`](https://developer.apple.com/documentation/swift/string) - One of the allowed DTMF characters:
    - digits: `0` to `9`
    - letters: `A` to `D`
    - symbols: `*` and `#`

### Returns

- `N/A`

### Throws

- [`DTMFError`](./DTMFError) - Error explaining why sending DTMF failed.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.sendDTMF("9")
```

\
\
<a name="camera-video"></a>

## `cameraVideo(cameraVideo)`

### Description

Toggles whether camera video should be enabled or not. For video calls it is enabled by default.

### Arguments

- `cameraVideo`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Whether camera video should be enabled
  or not.

### Returns

- `N/A`

### Throws

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.cameraVideo(true)
```

\
\
<a name="has-camera-video"></a>

## `hasCameraVideo()`

### Description

Returns information whether the current application call has camera video or not.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents whether the application call has camera
  video. `true` if it does, otherwise `false`.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.cameraVideo(!applicationCall.hasCameraVideo())
```

\
\
<a name="screen-share"></a>

## `screenShare(screenShare)`

### Description

Enables or disables sharing screen with the remote peer. Needs to be called after CallEstablishedEvent is received.

### Arguments

- `screenShare`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents if screen sharing is turned
  on or off.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.screenShare(true)
```

\
\
<a name="has-screen-share"></a>

## `hasScreenShare()`

### Description

Returns `true` if screen is being shared, otherwise else `false`.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Whether screen is being shared or not

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.screenShare(!applicationCall.hasScreenShare())
```

<a name="local-camera-track"></a>

## `localCameraTrack()`

### Description

Returns local camera track.

### Arguments

- `none`

### Returns

- [`VideoTrack?`](./VideoTrack) - Video track representing local camera stream. `nil` if there is no local camera video.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall() 
if let localCameraTrack = applicationCall.localCameraTrack() {
  if let localView = self.localView {
    localCameraTrack.addRenderer(localView)
  }
}
```

<a name="local-screen-share-track"></a>

## `localScreenShareTrack()`

### Description

Returns local screen share track.

### Arguments

- `none`

### Returns

- [`VideoTrack?`](./VideoTrack) - Video track representing local screen share stream. `nil` if there is no local screen
  share video.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall() 
if let localScreenShareTrack = applicationCall.localScreenShareTrack() {
  if let localView = self.localView {
    localScreenShareTrack.addRenderer(localView)
  }
}
```

\
\
<a name="set-camera-orientation"></a>

## `cameraOrientation(cameraOrientation)`

### Description

Change local camera orientation.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Camera orientation.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.cameraOrientation(CameraOrientation.front)
```

\
\
<a name="get-camera-orientation"></a>

## `cameraOrientation()`

### Description

Get current camera orientation.

### Arguments

- `none`

### Returns

- [`CameraOrientation`](./CameraOrientation) - Camera orientation.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
os_log("Camera orientation: %s", applicationCall.cameraOrientation())
```

\
\
<a name="pause-incoming-video"></a>

## `pauseIncomingVideo()`

### Description

Pauses incoming video media.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.pauseIncomingVideo()
```

\
\
<a name="resume-incoming-video"></a>

## `resumeIncomingVideo()`

### Description

Resumes incoming video media.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.resumeIncomingVideo()
```

\
\
<a name="low-data-mode"></a>

## `lowDataMode(enabled)`

### Description

Sets data consumption for audio calls based on the `enabled` argument.
If `enabled` is set to `true`, audio quality will worsen, as less data will be consumed.

### Arguments

- `enabled`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Bool value which sets the data consumption
  mode. If set to `true`, data consumption will be lowered, if set to `false`, data consumption will be back to default.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.lowDataMode(true)
```

\
\
<a name="get-data-channel"></a>

## `dataChannel()`

### Description

Returns an instance of the data channel used to send data.

### Arguments

- `none`

### Returns

- [`DataChannel?`](./DataChannel) - Instance of the data channel. `nil` if the data channel usage is not enabled.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
if let dataChannel = applicationCall.dataChannel() {
  //send text
}
```

\
\
<a name="hangup"></a>

## `hangup()`

### Description

Hangs up call.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let applicationCall = infobipRTC.getActiveApplicationCall()
applicationCall.hangup()
```
