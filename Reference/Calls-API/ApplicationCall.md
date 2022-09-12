- [`status: CallStatus`](#status)
- [`applicationCallEventListener: ApplicationCallEventListener?`](#application-call-event-listener)
- [`id() -> String`](#id)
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
- [`cameraOrientation(_ cameraOrientation: CameraOrientation) -> Void`](#set-camera-orientation)
- [`cameraOrientation() -> CameraOrientation`](#get-camera-orientation)
- [`hangup()`](#hangup)
\
\
<a name="status"></a>

## `status: CallStatus`

Represents current call status.

\
\
<a name="application-call-event-listener"></a>

## `applicationCallEventListener: ApplicationCallEventListener?`

Represents event handler for application call events.

\
\
<a name="id"></a>

## `id() -> String`

### Description

Returns a unique call identifier.

### Arguments

- `none`

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Call ID.

### Example

```swift
let token = obtainToken()
let applicationCallEventListener = createApplicationCallEventListener()
let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: applicationCallEventListener)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
os_log("Call ID: %s", applicationCall.id())
```

\
\
<a name="duration"></a>

## `duration() -> Int`

### Description

Returns call duration in seconds calculated from the time call was established. Initially, duration is `0`.

### Arguments

- `none`

### Returns

- [`Int`](https://developer.apple.com/documentation/swift/int) - Call duration

### Example

```swift
let token = obtainToken()
let applicationCallEventListener = createApplicationCallEventListener()
let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: applicationCallEventListener)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
...
func onHangup(_ callHangupEvent: CallHangupEvent) {
  os_log("Call duration: %d", applicationCall.duration())
}
```

\
\
<a name="start-time"></a>

## `startTime() -> Date?`

### Description

Returns time when the call started (but not yet established). Initially, startTime is `null`.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call started

### Example

```swift
let token = obtainToken()
let applicationCallEventListener = createApplicationCallEventListener()
let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: applicationCallEventListener)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
os_log("Start time: %@", applicationCall.startTime())
```

\
\
<a name="establish-time"></a>

## `establishTime() -> Date?`

### Description

Returns time when the call was established. Initially, establishTime is `null`.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call was established

### Example

```swift
let token = obtainToken()
let applicationCallEventListener = createApplicationCallEventListener()
let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: applicationCallEventListener)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
...
func onEstablished(_ callEstablishedEvent: CallEstablishedEvent) {
  os_log("Establish time: %@", applicationCall.establishTime())
}
```

\
\
<a name="end-time"></a>

## `endTime() -> Date?`

### Description

Returns time when the call finished. Initially, endTime is `null`.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call finished

### Example

```swift
let token = obtainToken()
let applicationCallEventListener = createApplicationCallEventListener()
let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: applicationCallEventListener)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
...
func onHangup(_ callHangupEvent: CallHangupEvent) {
  os_log("Call finished at: %@", applicationCall.endTime())
}
```

\
\
<a name="application-id"></a>

## `applicationId() -> String`

### Description

Returns a unique application identifier associated with your backend application.

### Arguments

- `none`

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Application ID.

### Example

```swift
let token = obtainToken()
let applicationCallEventListener = createApplicationCallEventListener()
let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: applicationCallEventListener)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
os_log("Call ID: %s", applicationCall.applicationId())
```

\
\
<a name="participants"></a>

## `participants() -> [Participant]`

### Description

Returns the list of participants currently connected with this application call.

### Arguments

- `none`

### Returns

- [`[Participant]`](./Participant) - List of participants.

### Example

```swift
let token = obtainToken()
let applicationCallEventListener = createApplicationCallEventListener()
let callApplicationRequest = CallApplicationRequest(token, applicationId: "45g2gql9ay4a2blu55uk1628", applicationCallEventListener: applicationCallEventListener)
let applicationCall = infobipRTC.callApplication(callApplicationRequest)
for (_, value) in applicationCall.participants() {
    os_log("Participant name: %s", value.endpoint.displayIdentifier)
}
```

\
\
<a name="remote-videos"></a>

## `remoteVideos() -> [String:RemoteVideo]`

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

## `mute(_ shouldMute: Bool) throws -> Void`

### Description

Toggles mute option.

### Arguments

- `shouldMute`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Whether call should be muted after action or not.

### Returns

- `none`

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.mute(true)
```

\
\
<a name="muted"></a>

## `muted() -> Bool`

### Description

Returns information whether audio is muted or not.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Is audio muted

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
// toggle audio depending on the current state
applicationCall.mute(!applicationCall.muted())
```

\
\
<a name="set-speakerphone"></a>

## `speakerphone(_ speakerphone: Bool, _ completionHandler: @escaping (Error?) -> Void)`

### Description

Toggles whether sound should be played on the speakerphone or not. When call is started, it is disabled by default.

### Arguments

- `enabled`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Whether sound should be played on the speakerphone or not.
- `completionHandler`: `(Error?) -> Void` - Completion handler receiving error if setting speakerphone fails

### Returns

- `none`

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.speakerphone(true)
```

\
\
<a name="get-speakerphone"></a>

## `speakerphone() -> Bool`

### Description

Returns information whether speakerphone is enabled or not.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Is speakerphone on

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.speakerphone(!applicationCall.speakerphone())
```

\
\
<a name="send-dtmf"></a>

## `sendDTMF(_ dtmf)`

### Description

Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments

- `dtmf`: [`String`](https://developer.apple.com/documentation/swift/string) - One of the allowed DTMF characters:
  - digits: `0` to `9`
  - letters: `A` to `D`
  - symbols: `*` and `#`

### Returns

- `none`

### Throws

- [`DTMFError`](./DTMFError) - Error explaining why sending DTMF failed.

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.sendDTMF("9")
```

\
\
<a name="camera-video"></a>

## `cameraVideo(cameraVideo: Bool) throws -> Void`

### Description

Toggles whether camera video should be enabled or not. For video calls it is enabled by default.

### Arguments

- `cameraVideo`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Whether camera video should be enabled or not.

### Returns

- `none`

### Throws

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.cameraVideo(true)
```

\
\
<a name="has-camera-video"></a>

## `hasCameraVideo() -> Bool`

### Description

Returns information whether the current application call has camera video or not.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents whether the application call has camera video.
`true` if it does, otherwise `false`.

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.cameraVideo(!applicationCall.hasCameraVideo())
```

\
\
<a name="screen-share"></a>

## `screenShare(screenShare: Bool) throws -> Void`

### Description

Enables or disables sharing screen with the remote peer. Needs to be called after CallEstablishedEvent is received.

### Arguments

- `screenShare`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents if screen sharing is turned on or off.

### Returns

- `none`

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.screenShare(true)
```

\
\
<a name="has-screen-share"></a>

## `hasScreenShare() -> Bool`

### Description

Returns `true` if screen is being shared, otherwise else `false`.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Whether screen is being shared or not

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.screenShare(!applicationCall.hasScreenShare())
```

\
\
<a name="set-camera-orientation"></a>

## `cameraOrientation(_ cameraOrientation: CameraOrientation) -> Void`

### Description

Change local camera orientation.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Camera orientation.

### Returns

- `none`

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.cameraOrientation(CameraOrientation.FRONT)
```

\
\
<a name="get-camera-orientation"></a>

## `cameraOrientation() -> CameraOrientation`

### Description

Get current camera orientation.

### Arguments

- `none`

### Returns

- [`CameraOrientation`](./CameraOrientation) - Camera orientation.

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
os_log("Camera orientation: %s", applicationCall.cameraOrientation())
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

- `none`

### Example

```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.hangup()
```
