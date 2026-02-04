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
- [`mute(_ shouldMute: Bool) throws -> Void`](#mute)
- [`muted() -> Bool`](#muted)
- [`speakerphone(_ speakerphone: Bool, _ completionHandler: @escaping (Error?) -> Void)`](#set-speakerphone)
- [`speakerphone() -> Bool`](#get-speakerphone)
- [`sendDTMF(_ dtmf: String) throws -> Void`](#send-dtmf)
- [`cameraVideo(cameraVideo: Bool) throws -> Void`](#camera-video)
- [`hasCameraVideo() -> Bool`](#has-camera-video)
- [`screenShare(screenShare: Bool) throws -> Void`](#screen-share) *(deprecated)*
- [`startScreenShare() throws -> Void`](#start-screen-share)
- [`startScreenShare(_ screenShareOptions: ScreenShareOptions) throws -> Void`](#start-screen-share-with-options)
- [`stopScreenShare() throws -> Void`](#stop-screen-share)
- [`hasScreenShare() -> Bool`](#has-screen-share)
- [`localCameraTrack() -> VideoTrack?`](#local-camera-track)
- [`localScreenShareTrack() -> VideoTrack?`](#local-screen-share-track)
- [`cameraOrientation() -> CameraOrientation`](#get-camera-orientation)
- [`cameraOrientation(_ cameraOrientation: CameraOrientation)`](#set-camera-orientation)
- [`pauseIncomingVideo() throws -> Void`](#pause-incoming-video)
- [`resumeIncomingVideo() throws -> Void`](#resume-incoming-video)
- [`audioQualityMode(_ mode: AudioQualityMode) -> Void`](#set-audio-quality-mode)
- [`audioQualityMode() -> AudioQualityMode`](#audio-quality-mode)
- [`dataChannel() -> DataChannel?`](#get-data-channel)
- [`videoFilter(_ videoFilter: VideoFilter?) -> Void`](#set-video-filter)
- [`videoFilter() -> VideoFilter?`](#get-video-filter)
- [`clearVideoFilter() -> Void`](#clear-video-filter)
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
// Retrieve the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()

// Set the room call event listener to be handled by 'self'
roomCall?.roomCallEventListener = self

// Get the room call event listener
let roomCallEventListener = roomCall?.roomCallEventListener
```

\
\
<a name="network-quality-event-listener"></a>

## `networkQualityEventListener`

### Description

Writable property representing the [event listener](./NetworkQualityEventListener) for local network quality events.

### Example

```swift
// Retrieve the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()

// Set the network quality event listener to be handled by 'self'
roomCall?.networkQualityEventListener = self

// Get the network quality event listener
let networkQualityEventListener = roomCall?.networkQualityEventListener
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
// Retrieve the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()

// Set the participant network quality event listener to be handled by 'self'
roomCall?.participantNetworkQualityEventListener = self

// Get the participant network quality event listener
let participantNetworkQualityEventListener = roomCall?.participantNetworkQualityEventListener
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
// Retrieve the active room call and get the audio device manager
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let audioDeviceManager = roomCall?.audioDeviceManager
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
// Retrieve the active room call and get the call options
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let options = roomCall?.options
```

\
\
<a name="status"></a>

## `status`

### Description

Read-only property representing the [status](./CallStatus) of the call.

### Example

```swift
// Retrieve the active room call and get the status
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let status = roomCall?.status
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
// Retrieve the active room call and get the room ID
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let roomCallId = roomCall?.id()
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
// Retrieve the active room call and get the room name
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let name = roomCall?.name()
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
// Retrieve the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()

// Define a function to handle the room left event
func onRoomLeft(_ roomLeftEvent: RoomLeftEvent) {
    // Get the duration of the active room call
    let duration = roomCall?.duration()
}
```

\
\
<a name="join-time"></a>

## `joinTime()`

### Description

Returns time when the user has joined the room. Initially, joinTime is `nil`.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the user has joined the room.

### Example

```swift
// Retrieve the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()

// Define a function to handle the room joined event
func onRoomJoined(_ roomJoinedEvent: RoomJoinedEvent) {
    // Get the join time of the active room call
    let joinTime = roomCall?.joinTime()
}
```

\
\
<a name="leave-time"></a>

## `leaveTime()`

### Description

Returns time when the user has left the room. Initially, leaveTime is `nil`.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the user has left the room.

### Example

```swift
// Retrieve the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()

// Define a function to handle the room left event
func onRoomLeft(_ roomLeftEvent: RoomLeftEvent) {
    // Get the leave time of the active room call
    let leaveTime = roomCall?.leaveTime()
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
// Retrieve the active room call and get the list of participants
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let participants = roomCall?.participants()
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
// Retrieve the active room call and get the map of remote videos for every participant that has video(s) enabled
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let remoteVideos = roomCall?.remoteVideos()
```

\
\
<a name="mute"></a>

## `mute(shouldMute)`

### Description

Mutes or unmutes the local participant’s microphone during an active call.

### Arguments

- `shouldMute`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Indicates whether the local
  participant’s microphone should be muted (`true`) or unmuted (`false`).

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why the mute operation failed.

### Example

```swift
if let roomCall = getInfobipRTCInstance().getActiveRoomCall() {
    do {
        // Mute the active room call
        try roomCall.mute(true)
    } catch {
       print("Error: \(error)")
   }
}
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
// Retrieve the active room call and check if it's muted
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let muted = roomCall?.muted()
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
// Enable speakerphone for the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
roomCall?.speakerphone(true) { error in
    // Handle any errors that may occur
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
// Retrieve the active room call and check if speakerphone is enabled
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let speakerphoneEnabled = roomCall?.speakerphone()
```

\
\
<a name="send-dtmf"></a>

## `sendDTMF(dtmf)`

### Description

Simulates a key press by sending a DTMF (Dual-Tone Multi-Frequency) signal to the remote participant.

### Arguments

- `dtmf`: [`String`](https://developer.apple.com/documentation/swift/string) - One of the allowed DTMF characters:
    - digits: `0` to `9`
    - letters: `A` to `D`
    - symbols: `*` and `#`

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why the DTMF sending operation failed.

### Example

```swift
if let roomCall = getInfobipRTCInstance().getActiveRoomCall() {
    do {
        // Send DTMF tone "9" through the active room call
        try roomCall.sendDTMF("9")
    } catch {
       print("Error: \(error)")
   }
}
```

\
\
<a name="camera-video"></a>

## `cameraVideo(cameraVideo)`

### Description

Enables or disables the local participant’s camera during a call. For video calls, the camera is enabled by default.

### Arguments

- `cameraVideo`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Specifies whether the local
  participant’s camera video should be enabled (`true`) or disabled (`false`).

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why the camera toggle operation failed.

### Example

```swift
if let roomCall = getInfobipRTCInstance().getActiveRoomCall() {
    do {
        // Enable camera video for the active room call
        try roomCall.cameraVideo(cameraVideo: true)
    } catch {
       print("Error: \(error)")
   }
}
```

> **Note**
>
> When your application goes into background, due to iOS limitations of needing a UI to continue capturing video frames,
> the video capture will stop until the application is back in foreground.
> To mitigate this, when your application is in background, you should either have a floating video component in order
> to continue capturing the video or stop the video completely.
> Below is an example of detecting when your application is in background and turning off the video.

### Example

```swift
// Observe application background notifications
NotificationCenter.default.addObserver(self, selector:#selector(appMovedToBackground), name: UIApplication.didEnterBackgroundNotification, object: nil)

@objc func appMovedToBackground() throws {
    if let roomCall = getInfobipRTCInstance().getActiveRoomCall() {
        do {
            try roomCall.cameraVideo(cameraVideo: false)
        } catch {
            print("Error: \(error)")
        }
    }
}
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
// Retrieve the active room call and check if camera video is enabled
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let hasCameraVideo = roomCall?.hasCameraVideo()
```

\
\
<a name="screen-share"></a>

## `screenShare(screenShare)` *(deprecated)*

> **Deprecated**
>
> Use [`startScreenShare()`](#start-screen-share) and [`stopScreenShare()`](#stop-screen-share) instead.

> **Availability**: iOS 11.0+

### Description

Starts or stops sharing the local participant's screen with the remote peer. Must be called after receiving the
[`RoomJoinedEvent`](./RoomJoinedEvent).

### Arguments

- `screenShare`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Specifies whether screen sharing is
  enabled (`true`) or disabled (`false`).

### Returns

- `N/A`

### Throws

- [`RoomCallError`](./RoomCallError) - Provides details about why the screen sharing operation failed.

### Example

```swift
if let roomCall = getInfobipRTCInstance().getActiveRoomCall() {
    do {
        // Enable screen sharing for the active room call
        try roomCall.screenShare(screenShare: true)
    } catch {
       print("Error: \(error)")
   }
}
```

\
\
<a name="start-screen-share"></a>

## `startScreenShare()`

> **Availability**: iOS 12.0+

### Description

Starts in-app screen sharing with default options. Captures only your application's content using `RPScreenRecorder`.
Must be called after receiving the [`RoomJoinedEvent`](./RoomJoinedEvent).

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`RoomCallError`](./RoomCallError) - Provides details about why starting screen share failed.

### Example

```swift
if let roomCall = getInfobipRTCInstance().getActiveRoomCall() {
    do {
        // Start in-app screen sharing
        try roomCall.startScreenShare()
    } catch {
        print("Error: \(error)")
    }
}
```

\
\
<a name="start-screen-share-with-options"></a>

## `startScreenShare(screenShareOptions)`

> **Availability**: iOS 12.0+

### Description

Starts screen sharing with the specified options. Supports both in-app and broadcast screen sharing modes.
Must be called after receiving the [`RoomJoinedEvent`](./RoomJoinedEvent).

For broadcast mode, this method sets up notification listeners and waits for the user to start the broadcast
via `RPSystemBroadcastPickerView`. The actual screen capture begins when the user taps the picker and starts
the broadcast.

### Arguments

- `screenShareOptions`: [`ScreenShareOptions`](./ScreenShareOptions) - Configuration for screen sharing including
  the mode (in-app or broadcast) and App Group identifier for broadcast mode.

### Returns

- `N/A`

### Throws

- [`RoomCallError`](./RoomCallError) - Provides details about why starting screen share failed.

### Example

```swift
if let roomCall = getInfobipRTCInstance().getActiveRoomCall() {
    do {
        // Start broadcast screen sharing (captures entire device screen)
        let options = ScreenShareOptions(mode: .broadcast, appGroup: "group.com.yourcompany.yourapp")
        try roomCall.startScreenShare(options)

        // Show the broadcast picker for user to start capture
        let picker = RPSystemBroadcastPickerView(frame: CGRect(x: 0, y: 0, width: 50, height: 50))
        picker.preferredExtension = "com.yourcompany.yourapp.BroadcastExtension"
        picker.showsMicrophoneButton = false
        view.addSubview(picker)
    } catch {
        print("Error: \(error)")
    }
}
```

> **Note**
>
> For broadcast screen sharing, you must:
> 1. Create a Broadcast Upload Extension target that subclasses `InfobipRTCSampleHandler`
> 2. Configure an App Group in both your main app and broadcast extension
> 3. Add `RPSystemBroadcastPickerView` to your UI for the user to start the broadcast
>
> See the [Broadcast Screen Share Setup Guide](./Broadcast-screen-share-(iOS-full-screen-share)) for detailed instructions.

\
\
<a name="stop-screen-share"></a>

## `stopScreenShare()`

> **Availability**: iOS 12.0+

### Description

Stops the current screen sharing session. For broadcast mode, this sends a stop request to the broadcast extension.

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`RoomCallError`](./RoomCallError) - Provides details about why stopping screen share failed.

### Example

```swift
if let roomCall = getInfobipRTCInstance().getActiveRoomCall() {
    do {
        try roomCall.stopScreenShare()
    } catch {
        print("Error: \(error)")
    }
}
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
  enabled, otherwise `false`.

### Example

```swift
// Retrieve the active room call and check if screen sharing is enabled
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let hasScreenShare = roomCall?.hasScreenShare()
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
// Retrieve the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()

// Check if there is a local camera track
if let localCameraTrack = roomCall?.localCameraTrack() {
    // If there is a local view available, add the camera track renderer to it
    if let localView = self.localView {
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
// Retrieve the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()

// Check if there is a local screen share track
if let localScreenShareTrack = roomCall?.localScreenShareTrack() {
    // If there is a local view available, add the screen share track renderer to it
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

Change the local camera facing mode. No action will be performed if the current camera facing mode is the same as the
requested one. Default is `front`.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Camera facing mode.

### Returns

- `N/A`

### Example

```swift
// Set the camera orientation to front for the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
roomCall?.cameraOrientation(CameraOrientation.front)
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
// Retrieve the active room call and get the camera orientation
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let cameraOrientation = roomCall?.cameraOrientation()
```

\
\
<a name="pause-incoming-video"></a>

## `pauseIncomingVideo()`

### Description

Pauses the reception of incoming video from the remote participant.

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why pausing incoming video failed.

### Example

```swift
if let roomCall = getInfobipRTCInstance().getActiveRoomCall() {
    do {
        // Pause the incoming video for the active room call
        try roomCall.pauseIncomingVideo()
    } catch {
       print("Error: \(error)")
   }
}
```

\
\
<a name="resume-incoming-video"></a>

## `resumeIncomingVideo()`

### Description

Resumes the reception of incoming video from the remote participant.

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why resuming incoming video failed.

### Example

```swift
if let roomCall = getInfobipRTCInstance().getActiveRoomCall() {
    do {
        // Resume the incoming video for the active room call
        try roomCall.resumeIncomingVideo()
    } catch {
       print("Error: \(error)")
   }
}
```

\
\
<a name="set-audio-quality-mode"></a>

## `audioQualityMode(mode)`

### Description

Sets the audio quality mode to a given enum value.

### Arguments

- `mode`: [`AudioQualityMode`](./AudioQualityMode) - Enum value that corresponds to the audio quality mode.

### Returns

- `N/A`

### Example

```swift
// Set the audio quality mode to low data for the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
roomCall?.audioQualityMode(.lowData)
```

\
\
<a name="audio-quality-mode"></a>

## `audioQualityMode()`

### Description

Returns the audio quality mode that is used during the call.

### Arguments

- `none`

### Returns

- [`AudioQualityMode`](./AudioQualityMode) - Enum value that corresponds to the audio quality mode.

### Example

```swift
// Retrieve the active room call audio quality mode
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let audioQualityMode = roomCall?.audioQualityMode()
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
// Retrieve the active room call and get the data channel
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let dataChannel = roomCall?.dataChannel()
```

\
\
<a name="set-video-filter"></a>

## `videoFilter(videoFilter?)`

### Description

This method sets the video filter to be used during the video call. Passing `nil` will remove and release any already
existing video filter.

### Arguments

- `videoFilter`: [`VideoFilter?`](./VideoFilter) - An instance of `VideoFilter`.

### Returns

- `N/A`

### Example

```swift
// Create a video filter
let videoFilter = createVideoFilter()

// Set the video filter for the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
roomCall?.videoFilter(videoFilter)
```

\
\
<a name="get-video-filter"></a>

## `videoFilter()`

### Description

This method returns the instance of [`VideoFilter`](./VideoFilter) currently in use or `nil` if no video filter is set.

### Arguments

- `none`

### Returns

- [`VideoFilter?`](./VideoFilter) - An instance of `VideoFilter`.

### Example

```swift
// Retrieve the active room call and get the video filter
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
let videoFilter = roomCall?.videoFilter()
```

\
\
<a name="clear-video-filter"></a>

## `clearVideoFilter()`

### Description

This convenience method removes the video filter if it is present.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
// Clear the video filter for the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
roomCall?.clearVideoFilter()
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
// Leave the active room call
let roomCall = getInfobipRTCInstance().getActiveRoomCall()
roomCall?.leave()
```
