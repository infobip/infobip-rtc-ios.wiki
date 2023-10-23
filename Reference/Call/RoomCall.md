- [`roomCallEventListener: RoomCallEventListener?`](#room-call-event-listener)
- [`networkQualityEventListener: NetworkQualityEventListener?`](#network-quality-event-listener)
- [`participantNetworkQualityEventListener: ParticipantNetworkQualityEventListener?`](#participant-network-quality-event-listener)
- [`audioDeviceManager: AudioDeviceManager`](#audio-device-manager)
- [`options: RoomCallOptions`](#options)
- [`status: CallStatus`](#status)
- [`id() -> String`](#id)
- [`name() -> String`](#name)
- [`duration() -> Int`](#duration)
- [`joinTime() -> Date?`](#join-time)
- [`leaveTime() -> Date?`](#leave-time)
- [`participants() -> [Participant]`](#participants)
- [`remoteVideos() -> [String:RemoteVideo]`](#remote-videos)
- [`mute(_ shouldMute: Bool)`](#mute)
- [`muted() -> Bool`](#muted)
- [`speakerphone(_ speakerphone: Bool)`](#speakerphone)
- [`speakerphone() -> Bool`](#is-speakerphone)
- [`sendDTMF(_ dtmf: String) throws -> Void`](#send-dtmf)
- [`cameraVideo(cameraVideo: Bool) -> Void`](#camera-video)
- [`hasCameraVideo() -> Bool`](#has-camera-video)
- [`screenShare(screenShare: Bool) -> Void`](#screen-share)
- [`hasScreenShare() -> Bool`](#has-screen-share)
- [`localCameraTrack() -> VideoTrack?`](#local-camera-track)
- [`localScreenShareTrack() -> VideoTrack?`](#local-screen-share-track)
- [`cameraOrientation() -> CameraOrientation`](#get-camera-orientation)
- [`cameraOrientation(_ cameraOrientation: CameraOrientation)`](#set-camera-orientation)
- [`pauseIncomingVideo() throws -> Void`](#pause-incoming-video)
- [`resumeIncomingVideo() throws -> Void`](#resume-incoming-video)
- [`lowDataMode(_ enabled: Bool) -> Void`](#low-data-mode)
- [`dataChannel() -> DataChannel?`](#get-data-channel)
- [`leave()`](#leave)

\
\
<a name="room-call-event-listener"></a>

## `roomCallEventListener`

### Description

Writable property representing the
[event handler](./RoomCallEventListener) for room call events.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
let roomCallEventListener = roomCall.roomCallEventListener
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
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.networkQualityEventListener = self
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
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.participantNetworkQualityEventListener = self
```

\
\
<a name="audio-device-manager"></a>

## `audioDeviceManager`

### Description

Read-only property representing the [audio device manager](./AudioDeviceManager) which is responsible for handling audio
devices during the call.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
let availableDevices = roomCall.audioDeviceManager.availableAudioDevices
```

\
\
<a name="options"></a>

## `options`

### Description

Read-only property representing the [call options](./RoomCallOptions) with which the
room is joined.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
let options = roomCall.options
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
let roomCall = infobipRTC.getActiveRoomCall()
os_log("Call status: %s", roomCall.status)
```

\
\
<a name="id"></a>

## `id()`

### Description

Returns a unique room call identifier.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `id` field representing a unique
  room identifier on Infobip RTC platform.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
os_log("Room ID: %s", roomCall.id())
```

\
\
<a name="name"></a>

## `name()`

### Description

Returns a room name.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `name` field representing a room
  name chosen by a room creator.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
os_log("Room name: %s", roomCall.name())
```

\
\
<a name="duration"></a>

## `duration()`

### Description

Returns call duration in seconds calculated from the time of joining a room. Initially, duration is `0`.

### Arguments

- `none`

### Returns

- [`Int`](https://developer.apple.com/documentation/swift/int) - Call duration

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let roomRequest = RoomRequest(token, roomName: "room-demo", roomCallEventListener: self)
let roomCall = infobipRTC.joinRoom(roomRequest)
...
func onRoomLeft(_ roomLeftEvent: RoomLeftEvent) {
  os_log("Call duration: %d", roomCall.duration())
}
```

\
\
<a name="join-time"></a>

## `joinTime()`

### Description

Returns time when the user has joined the room. Initially, joinTime is `null`.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the user has joined the room.

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let roomRequest = RoomRequest(token, roomName: "room-demo", roomCallEventListener: self)
let roomCall = infobipRTC.joinRoom(roomRequest)
...
func onEstablished(_ callEstablishedEvent: CallEstablishedEvent) {
  os_log("Establish time: %@", roomCall.joinTime())
}
```

\
\
<a name="leave-time"></a>

## `leaveTime()`

### Description

Returns time when the user has left the room. Initially, leaveTime is `null`.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the user has left the room.

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let roomRequest = RoomRequest(token, roomName: "room-demo", roomCallEventListener: self)
let roomCall = infobipRTC.joinRoom(roomRequest)
...
func onRoomLeft(_ roomLeftEvent: RoomLeftEvent) {
  os_log("Left room at: %d", roomCall.leaveTime())
}
```

\
\
<a name="participants"></a>

## `participants()`

### Description

Returns the list of participants currently present in the room.

### Arguments

- `none`

### Returns

- [`[Participant]`](./Participant) - List of participants.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
for (_, value) in roomCall.participants() {
    os_log("Participant name: %s", value.endpoint.displayIdentifier)
}
```

\
\
<a name="remote-videos"></a>

## `remoteVideos()`

### Description

Returns a map of other participants' videos who currently have their video(s) enabled in the room.

### Arguments

- `none`

### Returns

- [`[String:RemoteVideo]`](./RemoteVideo) - Map that contains remote videos as values and participants' identifiers as
  keys.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
let remoteVideos = roomCall.remoteVideos()
os_log("Number of participants with video in the room is %d", remoteVideos.keys.count)
```

\
\
<a name="mute"></a>

## `mute(_ shouldMute)`

### Description

Controls whether the user's audio in the room call should be muted after this action. Disabled by default.

### Arguments

- `shouldMute`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio should be muted,
  otherwise `false`.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.mute(true)
```

\
\
<a name="muted"></a>

## `muted()`

### Description

Returns information whether the user's audio in the room is muted.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio is muted, otherwise `false`.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
// toggle audio depending on the current state
roomCall.mute(!roomCall.muted())
```

\
\
<a name="speakerphone"></a>

## `speakerphone(speakerphone)`

### Description

Controls whether the audio should be played on the speakerphone. Disabled by default.

### Arguments

- `speakerphone`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio should be played
  on speakerphone, otherwise `false`.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.speakerphone(true)
```

\
\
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
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
// toggle speakerphone depending on the current state
roomCall.speakerphone(!roomCall.speakerphone())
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
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.sendDTMF("9")
```

\
\
<a name="camera-video"></a>

## `cameraVideo(cameraVideo)`

### Description

Controls whether the local camera video should be enabled.

### Arguments

- `cameraVideo`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if local camera video should be
  enabled, otherwise `false`.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.cameraVideo(cameraVideo: true)
```

\
\
<a name="has-camera-video"></a>

## `hasCameraVideo()`

### Description

Returns information whether the user has local camera video enabled.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the user has local camera video enabled,
  otherwise`false`.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
os_log("User has camera video: %@", roomCall.hasCameraVideo())
```

\
\
<a name="screen-share"></a>

## `screenShare(screenShare)`

### Description

Controls whether the local screen share video should be enabled.

### Arguments

- `screenShare`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if local screen share video
  should be enabled, otherwise `false`.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.screenShare(screenShare: true)
```

\
\
<a name="has-screen-share"></a>

## `hasScreenShare()`

### Description

Returns information whether the user has local screen share video enabled.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the user has local screen share video
  enabled, otherwise`false`.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
os_log("User has screen share video: %@", roomCall.hasScreenShare())
```

\
\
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

let roomCall = infobipRTC.getActiveRoomCall()
if let localCameraTrack = roomCall.localCameraTrack() {
  if let localView = self.localView 
      localCameraTrack.addRenderer(localView)
  }
}
```

\
\
<a name="local-screen-share-track"></a>

## `localScreenShareTrack()`

### Description

Returns local screen share track.

### Arguments

- `none`

### Returns

- [`VideoTrack?`](./VideoTrack) - Video track representing local screen share stream. `nil` if there is no local screen
  share.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let roomCall = infobipRTC.getActiveRoomCall()
if let localScreenShareTrack = roomCall.localScreenShareTrack() {
  if let localView = self.localView 
      localScreenShareTrack.addRenderer(localView)
  }
}
```

\
\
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
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
os_log("Camera facing mode: %s", roomCall.cameraOrientation().rawValue)
```

\
\
<a name="set-camera-orientation"></a>

## `cameraOrientation(_ cameraOrientation)`

### Description

Change the local camera facing mode. No action will be performed if the current camera facing mode is the same as the
requested one. Default is `front`.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Camera facing mode.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.cameraOrientation(CameraOrientation.front) 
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
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.pauseIncomingVideo()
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
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.resumeIncomingVideo()
```

\
\
<a name="low-data-mode"></a>

## `lowDataMode(enabled)`

### Description

Sets data consumption for audio calls based on the `enabled` argument.
If `enabled` is set to `true`, audio quality will worsen, as data consumption will be lower.

### Arguments

- `enabled`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Bool value which sets the data consumption
  mode. If set to `true`, data consumption will be lowered, if set to `false`, data consumption will be back to default.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.lowDataMode(true)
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
let roomCall = infobipRTC.getActiveRoomCall()
if let dataChannel = roomCall.dataChannel() {
  //send text
}
```

\
\
<a name="leave"></a>

## `leave()`

### Description

Leaves the room, which results in the following events:

- user who left the room receives the [`RoomLeftEvent`](./RoomLeftEvent)
- all the other participants who remained in the room receive the [`ParticipantLeftEvent`](./ParticipantLeftEvent)
  referencing the participant who left the room

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
roomCall.leave()
```
