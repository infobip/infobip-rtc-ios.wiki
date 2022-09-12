- [`delegate: CallDelegate?`](#delegate)
- [`networkQualityDelegate: NetworkQualityDelegate?`](#network-quality-delegate)
- [`status: CallStatus`](#status)
- [`options: CallOptions`](#options)
- [`id() -> String`](#id)
- [`source() -> RTCUser`](#source)
- [`destination() -> RTCUser`](#destination)
- [`correlationId() -> String`](#correlation-id)
- [`startTime() -> Date?`](#start-time)
- [`establishTime() -> Date?`](#establish-time)
- [`endTime() -> Date?`](#end-time)
- [`duration() -> Int`](#duration)
- [`mute(_ shouldMute: Bool)`](#mute)
- [`muted() -> Bool`](#muted)
- [`sspeakerphone(_ speakerphone: Bool)`](#speakerphone)
- [`speakerphone() -> Bool`](#is-speakerphone)
- [`sendDTMF(_ dtmf: String) throws -> Void`](#send-dtmf)
- [`hasLocalVideo() -> Bool`](#has-local-video)
- [`hasRemoteVideo() -> Bool`](#has-remote-video)
- [`localVideoTrack() -> VideoTrack?`](#local-video-track)
- [`remoteVideoTrack() -> VideoTrack?`](#remote-video-track)
- [`localVideo(localVideo: Bool) -> Void`](#local-video)
- [`screenShare(screenShare: Bool) -> Void`](#screen-share)
- [`hasScreenShare() -> Bool`](#has-screen-share)
- [`hangup()`](#hangup)
- [`cameraOrientation(_ cameraOrientation: CameraOrientation, _ completionHandler: (VideoTrack?) -> Void)`](#set-camera-orientation)
- [`cameraOrientation() -> CameraOrientation`](#get-camera-orientation)
- [`recordingOptions() -> RecordingOptions`](#recording-options)

<a name="delegate"></a>

## `delegate`

### Description

Configures a delegate for call events.

### Example

```swift
let call = InfobipRTC.getActiveCall()
call.delegate = self
```

<a name="network-quality-delegate"></a>

## `networkQualityDelegate`

### Description

Configures a delegate for network quality events.

### Example

```swift
let call = InfobipRTC.getActiveCall()
call.networkQualityDelegate = self
```

<a name="status"></a>

## `status`

### Description

Getter for the `status` field.

### Returns

- [`CallStatus`](./CallStatus) - Value of the `status` field representing the status of the call.

### Example

```swift
let status = outgoingCall.status
```

<a name="options"></a>

## `options`

### Description

Getter for `options` field.

### Returns

- [`CallOptions`](.CallOptions) - Value of the `options` field representing additional options used to configure the
  call.

### Example

```swift
let options = outgoingCall.options
```

<a name="id"></a>

## `id()`

### Description

Returns a unique call identifier on Infobip RTC platform.

### Arguments

- `none`

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Call ID.

### Example

```swift
let token = obtainToken()
let call = infobipRTC.call(CallRequest("alice", token, callDelegate: self))
os_log("Call ID: %s", call.id())
```

<a name="source"></a>

## `source()`

### Description

Returns the user who initiated the call.

### Arguments

- `none`

### Returns

- [`RTCUser`](./RTCUser) - User who initiated the call.

### Example

```swift
let source = outgoingCall.source()
```

<a name="destination"></a>

## `destination()`

### Description

Returns the user who was called.

### Arguments

- `none`

### Returns

- [`RTCUser`](./RTCUser) - User who was called.

### Example

```swift
let destination = outgoingCall.destination()
```

<a name="correlation-id"></a>

## `correlationId()`

### Description

Returns a unique conversation identifier shared for every call leg included in a single conversation.

### Arguments

- `none`

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Correlation ID.

### Example

```swift
let token = obtainToken()
let call = infobipRTC.call(CallRequest(token, destination: "alice", callDelegate: self))
os_log("CorrelationId ID: %s", call.correlationId())
```

<a name="start-time"></a>

## `startTime()`

### Description

Returns the time when the call started (but not yet established).

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call was initiated. `nil` if the
  call has not started yet.

### Example

```swift
let token = obtainToken()
let call = InfobipRTC.call(CallRequest(token, destination: "alice", callDelegate: self))
os_log("Start time: %@", call.startTime())
```

<a name="establish-time"></a>

## `establishTime()`

### Description

Returns the time when the call was established.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call was
  established ([`CallEstablishedEvent`](./CallEstablishedEvent) was fired). `nil` if the call has not established yet.

### Example

```swift
let token = obtainToken()
let call = InfobipRTC.call(CallRequest(token, destination: "alice", callDelegate: self))
...
func onEstablished(_ callEstablishedEvent: CallEstablishedEvent) {
  os_log("Establish time: %@", call.establishTime())
}
```

<a name="end-time"></a>

## `endTime()`

### Description

Returns the time when the call finished.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call finished. `nil` if the call
  has not finished yet.

### Example

```swift
let token = obtainToken()
let call = InfobipRTC.call(CallRequest(token, destination: "alice", callDelegate: self))
...
func onHangup(_ callHangupEvent: CallHangupEvent) {
  os_log("Call finished at: %@", call.endTime())
}
```

<a name="duration"></a>

## `duration()`

### Description

Returns call duration in seconds calculated from the time call was established.

### Arguments

- `none`

### Returns

- [`Int`](https://developer.apple.com/documentation/swift/int) - Call duration in seconds. `0` if the call has not
  established yet.

### Example

```swift
let token = obtainToken()
let call = InfobipRTC.call(CallRequest(token, destination: "alice", callDelegate: self))
...
func onHangup(_ callHangupEvent: CallHangupEvent) {
  os_log("Call duration: %d", call.duration())
}
```

<a name="mute"></a>

## `mute(_ shouldMute)`

### Description

Controls whether the user's audio in the call should be muted after this action. Disabled by default.

### Arguments

- `shouldMute`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio should be muted,
  otherwise `false`.

### Returns

- `none`

### Example

```swift
call.mute(true)
```

<a name="muted"></a>

## `muted()`

### Description

Returns information whether the user's audio in the call is muted.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio is muted, otherwise `false`.

### Example

```swift
let call = InfobipRTC.getActiveCall()
// toggle audio depending on the current state
call.mute(!call.muted())
```

<a name="speakerphone"></a>

## `speakerphone(_ speakerphone)`

### Description

Controls whether the audio should be played on the speakerphone. Disabled by default.

### Arguments

- `speakerphone`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio should be played
  on speakerphone, otherwise `false`.

### Returns

- `none`

### Example

```swift
call.speakerphone(true)
```

<a name="is-speakerphone"></a>

## `speakerphone()`

### Description

Returns information whether speakerphone is enabled.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the speakerphone is enabled,
  otherwise `false`.

### Example

```swift
let call = InfobipRTC.getActiveCall()
// toggle speakerphone depending on the current state
call.speakerphone(!call.speakerphone())
```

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
call.sendDTMF("9")
```

<a name="has-local-video"></a>

## `hasLocalVideo()`

### Description

Returns information whether the call has local video.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the call has local video, otherwise
  `false`.

### Example

```swift
let call = InfobipRTC.getActiveCall()
os_log("Call has local video: %@", call.hasLocalVideo())
```

<a name="has-remote-video"></a>

## `hasRemoteVideo()`

### Description

Returns information whether the call has remote video.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the call has remote video,
  otherwise `false`.

### Example

```swift
let call = InfobipRTC.getActiveCall()
os_log("Call has remote video: %@", call.hasRemoteVideo())
```

<a name="local-video-track"></a>

## `localVideoTrack()`

### Description

Returns local video track.

### Arguments

- `none`

### Returns

- [`VideoTrack?`](./VideoTrack) - Video track representing local video stream. `nil` if there is no local video.

### Example

```swift
let call = InfobipRTC.getActiveCall() 
if let localVideoTrack = call.localVideoTrack() {
  if let localView = self.localView {
    localVideoTrack.addRenderer(localView)
  }
}
```

<a name="remote-video-track"></a>

## `remoteVideoTrack()`

### Description

Returns remote video track.

### Arguments

- `none`

### Returns

- [`VideoTrack?`](./VideoTrack) - Video track representing remote video stream. `nil` if there is no remote video.

### Example

```swift
let call = InfobipRTC.getActiveCall() 
if let remoteVideoTrack = call.remoteVideoTrack() {
  if let remoteView = self.remoteView {
    remoteVideoTrack.addRenderer(remoteView)
  }
}
```

<a name="local-video"></a>

## `localVideo(localVideo)`

### Description

Controls whether local video should be enabled. When making a video call, it is enabled by default.

### Arguments

- `localVideo`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if local video should be
  enabled, otherwise `false`.

### Returns

- `none`

### Example

```swift
let call = InfobipRTC.getActiveCall()
call.localVideo(localVideo: true)
```

<a name="screen-share"></a>

## `screenShare(screenShare)`

### Description

Controls whether the screen should be shared with the remote peer. This method is available only on iOS 11 or later.

### Arguments

- `screenShare`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if screen should be shared,
  otherwise `false`.

### Returns

- `none`

### Example

```swift
let call = InfobipRTC.getActiveCall()
call.screenShare(screenShare: true)
```

<a name="has-screen-share"></a>

## `hasScreenShare()`

### Description

Returns information whether the screen is being shared with the remote peer.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if screen is being shared, otherwise `false`.

### Example

```swift
let call = InfobipRTC.getActiveCall()
os_log("Screen is shared: %@", call.hasScreenShare())
```

<a name="hangup"></a>

## `hangup()`

### Description

Hangs up the call, which ends up in both parties receiving the [`CallHangupEvent`](CallHangupEvent), after the hangup is
processed by Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `none`

### Example

```swift
let token = obtainToken()
let call = InfobipRTC.call(CallRequest(token, destination: "alice", callDelegate: self))
call.hangup()
```

<a name="set-camera-orientation"></a>

## `cameraOrientation(_ cameraOrientation, _ completionHandler)`

### Description

Change the local camera facing mode. No action will be performed if the current camera facing mode is the same as the
requested one. Default is `front`.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Camera facing mode.
- `completionHandler`: `(VideoTrack?) -> Void` - Completion handler receiving updated local [`VideoTrack`](./VideoTrack)
  .

### Returns

- `none`

### Example

```swift
let call = InfobipRTC.getActiveCall()
call.cameraOrientation(CameraOrientation.front) { localVideoTrack in
 if let localView = self.localView {
      localVideoTrack?.addRenderer(localView)
  }
}
```

<a name="get-camera-orientation"></a>

## `cameraOrientation()`

### Description

Returns the current camera facing mode.

### Arguments

- `none`

### Returns

- [`CameraOrientation`](./CameraOrientation) - Camera facing mode.

### Example

```swift
let call = InfobipRTC.getActiveCall()
os_log("Camera facing mode: %s", call.cameraOrientation().rawValue)
```

<a name="recording-options"></a>

## `recordingOptions()`

### Description

Returns recording configuration controlling whether audio and / or video stream should be recorded.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) - Recording configuration.

### Example

```swift
let call = InfobipRTC.getActiveCall()
let recordingOptions = call.recordingOptions()
os_log("Audio is being recorded: %@, video is being recored: %@", recordingOptions.audio, recordingOptions.video)
```
