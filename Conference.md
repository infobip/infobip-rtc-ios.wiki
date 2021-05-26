* [`id: String`](#id)
* [`status: ConferenceStatus`](#status)
* [`leave()`](#leave)
* [`mute(_ shouldMute: Bool)`](#mute)
* [`muted(): Bool`](#muted)
* [`speakerphone(_ speakerphone: Bool)`](#speakerphone)
* [`speakerphone(): Bool`](#isSpeakerphone)
* [`users(): [ConferenceUser]`](#users)
* [`startTime(): Date?`](#startTime)
* [`joinTime(): Date?`](#joinTime)
* [`endTime(): Date?`](#endTime)

<a name="id"></a>

## `id`

### Description

Getter for the `id` field.

### Returns

* [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `id` field representing a unique
  conference identifier on Infobip RTC platform.

### Example

```swift
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, "conference-demo", self)
let conference = InfobipRTC.joinConference(conferenceRequest)
os_log("Conference ID: %s", conference.id)
```

<a name="status"></a>

## `status`

### Description

Getter for the `status` field.

### Returns

* [`ConferenceStatus`](./ConferenceStatus) - Value of the `status` field representing the status of the conference call.

### Example

```swift
let status = conference.status
```

<a name="leave"></a>

## `leave()`

### Description

Leaves the conference, which results in the following events:

* user who left the conference room receives the [`LeftEvent`](./LeftEvent)
* all other users who remained in the conference room receive the [`UserLeftEvent`](./UserLeftEvent) containing the user
  who left the conference room

### Arguments

* `none`

### Returns

* `none`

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

* `shouldMute`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio should be muted,
  otherwise `false`.

### Returns

* `none`

### Example

```swift
conference.mute(true)
```

<a name="muted"></a>

## `muted()`

### Description

Returns information whether the user's audio in the conference is muted.

### Arguments

* `none`

### Returns

* [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio is muted, otherwise `false`.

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

* `speakerphone`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio should be played
  on speakerphone, otherwise `false`.

### Returns

* `none`

### Example

```swift
conference.speakerphone(true)
```

<a name="isSpeakerphone"></a>

## `speakerphone()`

### Description

Returns information whether speakerphone is enabled.

### Arguments

* `none`

### Returns

* [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the speakerphone is enabled,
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

* `none`

### Returns

* [`[ConferenceUser]`](./ConferenceUser) - List of conference users.

### Example

```swift
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, "conference-demo", self)
let conference = InfobipRTC.joinConference(conferenceRequest)
os_log("Number of users in the conference is %d", conference.users().count)
```

<a name="startTime"></a>

## `startTime()`

### Description

Returns the time when the user started joining the conference room.

### Arguments

* `none`

### Returns

* [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when
  the [`joinConference`](./InfobipRTC#joinConference) method is called. `nil` if the user has not initiated the process
  of joining the conference call yet.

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

* `none`

### Returns

* [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the user joined the conference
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

* `none`

### Returns

* [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the user left the conference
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
