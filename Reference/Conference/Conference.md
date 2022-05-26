- [`id: String`](#id)
- [`options: ConferenceOptions`](#options)
- [`status: ConferenceStatus`](#status)
- [`cameraOrientation() -> CameraOrientation`](#getCameraOrientation)
- [`cameraOrientation(_ cameraOrientation: CameraOrientation, _ completionHandler: (VideoTrack?) -> Void)`](#setCameraOrientation)
- [`cameraVideo(cameraVideo: Bool) -> Void`](#cameraVideo)
- [`hasCameraVideo() -> Bool`](#hasCameraVideo)
- [`hasScreenShare() -> Bool`](#hasScreenShare)
- [`screenShare(screenShare: Bool) -> Void`](#screenShare)
- [`leave()`](#leave)
- [`mute(_ shouldMute: Bool)`](#mute)
- [`muted() -> Bool`](#muted)
- [`speakerphone(_ speakerphone: Bool)`](#speakerphone)
- [`speakerphone() -> Bool`](#isSpeakerphone)
- [`users() -> [ConferenceUser]`](#users)
- [`remoteVideos() -> [String:RemoteVideo]`](#remoteVideos)
- [`startTime() -> Date?`](#startTime)
- [`joinTime() -> Date?`](#joinTime)
- [`endTime() -> Date?`](#endTime)

<a name="id"></a>

## `id`

### Description

Getter for the `id` field.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `id` field representing a unique
  conference identifier on Infobip RTC platform.

### Example

```swift
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, "conference-demo", self)
let conference = InfobipRTC.joinConference(conferenceRequest)
os_log("Conference ID: %s", conference.id)
```

<a name="options"></a>

## `options`

### Description

Getter for the `options` field.

### Returns

- [`ConferenceOptions`](.ConferenceOptions) - Value of the `options` field representing additional options used to
  configure the conference call.

### Example

```swift
let options = conference.options
```

<a name="status"></a>

## `status`

### Description

Getter for the `status` field.

### Returns

- [`ConferenceStatus`](./ConferenceStatus) - Value of the `status` field representing the status of the conference call.

### Example

```swift
let status = conference.status
```

<a name="getCameraOrientation"></a>

## `cameraOrientation()`

### Description

Returns the current camera facing mode.

### Arguments

- `none`

### Returns

- [`CameraOrientation`](./CameraOrientation) - Camera facing mode.

### Example

```swift
let conference = InfobipRTC.getActiveConference()
os_log("Camera facing mode: %s", conference.cameraOrientation().rawValue)
```

<a name="setCameraOrientation"></a>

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
let conference = InfobipRTC.getActiveConference()
conference.cameraOrientation(CameraOrientation.front) { localVideoTrack in
 if let localView = self.localView {
      localVideoTrack?.addRenderer(localView)
  }
}
```

<a name="cameraVideo"></a>

## `cameraVideo(cameraVideo)`

### Description

Controls whether the local camera video should be enabled.

### Arguments

- `cameraVideo`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if local camera video should be
  enabled, otherwise `false`.

### Returns

- `none`

### Example

```swift
let conference = InfobipRTC.getActiveConference()
conference.cameraVideo(cameraVideo: true)
```

<a name="hasCameraVideo"></a>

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
let conference = InfobipRTC.getActiveConference()
os_log("User has camera video: %@", conference.hasCameraVideo())
```

<a name="hasScreenShare"></a>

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
let conference = InfobipRTC.getActiveConference()
os_log("User has screen share video: %@", conference.hasScreenShare())
```

<a name="screenShare"></a>

## `screenShare(screenShare)`

### Description

Controls whether the local screen share video should be enabled.

### Arguments

- `screenShare`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if local screen share video
  should be enabled, otherwise `false`.

### Returns

- `none`

### Example

```swift
let conference = InfobipRTC.getActiveConference()
conference.screenShare(screenShare: true)
```

<a name="leave"></a>

## `leave()`

### Description

Leaves the conference, which results in the following events:

- user who left the conference room receives the [`LeftEvent`](./LeftEvent)
- all other users who remained in the conference room receive the [`UserLeftEvent`](./UserLeftEvent) containing the user
  who left the conference room

### Arguments

- `none`

### Returns

- `none`

### Example

```swift
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, "conference-demo", self)
let conference = InfobipRTC.joinConference(conferenceRequest)
conference.leave()
```

<a name="mute"></a>

## `mute(_ shouldMute)`

### Description

Controls whether the user's audio in the conference call should be muted after this action. Disabled by default.

### Arguments

- `shouldMute`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio should be muted,
  otherwise `false`.

### Returns

- `none`

### Example

```swift
conference.mute(true)
```

<a name="muted"></a>

## `muted()`

### Description

Returns information whether the user's audio in the conference is muted.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio is muted, otherwise `false`.

### Example

```swift
let conference = InfobipRTC.getActiveConference()
// toggle audio depending on the current state
conference.mute(!conference.muted())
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
conference.speakerphone(true)
```

<a name="isSpeakerphone"></a>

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
let conference = InfobipRTC.getActiveConference()
// toggle speakerphone depending on the current state
conference.speakerphone(!conference.speakerphone())
```

<a name="users"></a>

## `users()`

### Description

Returns a list of users who are currently in the conference room.

### Arguments

- `none`

### Returns

- [`[ConferenceUser]`](./ConferenceUser) - List of conference users.

### Example

```swift
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, "conference-demo", self)
let conference = InfobipRTC.joinConference(conferenceRequest)
os_log("Number of users in the conference is %d", conference.users().count)
```

<a name="remoteVideos"></a>

## `remoteVideos()`

### Description

Returns a map of other users' videos who currently have their video(s) enabled in the conference room.

### Arguments

- `none`

### Returns

- [`[String:RemoteVideo]`](./RemoteVideo) - Map that contains remote videos as values and users' identities as keys.

### Example

```swift
let conference = InfobipRTC.getActiveConference()
let remoteVideos = conference.remoteVideos()
os_log("Number of users with video in the conference is %d", remoteVideos.keys.count)
```

<a name="startTime"></a>

## `startTime()`

### Description

Returns the time when the user started joining the conference room.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when
  the [`joinConference`](./InfobipRTC#joinConference) <img src="https://img.shields.io/badge/-Early_access-yellow" height="15" /> method is called.
  `nil` if the user has not initiated the process of joining the conference call yet.

### Example

```swift
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, "conference-demo", self)
let conference = InfobipRTC.joinConference(conferenceRequest)
os_log("Start time: %@", conference.startTime())
```

<a name="joinTime"></a>

## `joinTime()`

### Description

Returns the time when the user joined the conference room.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the user joined the conference
  call ([`JoinedEvent`](./JoinedEvent) was fired). `nil` if the user has not joined the conference call yet.

### Example

```swift
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, "conference-demo", self)
let conference = InfobipRTC.joinConference(conferenceRequest)
....
func onJoined(joinedEvent: JoinedEvent) {
  os_log("Join time: %@", conference.joinTime())
}
```

<a name="endTime"></a>

## `endTime()`

### Description

Returns time when the user left the conference room.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the user left the conference
  call ([`LeftEvent`](./LeftEvent) was fired). `nil` if the user is still in the conference.

### Example

```swift
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, "conference-demo", self)
let conference = InfobipRTC.joinConference(conferenceRequest)
...
func onLeft(leftEvent: LeftEvent) {
  os_log("End time: %@", conference.endTime())
}
```
