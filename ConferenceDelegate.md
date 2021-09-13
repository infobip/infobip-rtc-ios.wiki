* [`onJoined(joinedEvent: JoinedEvent)`](#onJoined)
* [`onLeft(leftEvent: LeftEvent)`](#onLeft)
* [`onUserJoined(userJoinedEvent: UserJoinedEvent)`](#onUserJoined)
* [`onUserLeft(userLeftEvent : UserLeftEvent)`](#onUserLeft)
* [`onUserMuted(userMutedEvent : UserMutedEvent)`](#onUserMuted)
* [`onUserUnmuted(userUnmutedEvent : UserUnmutedEvent)`](#onUserUnmuted)
* [`onLocalCameraVideoAdded(localCameraVideoAddedEvent: LocalVideoAddedEvent)`](#onLocalCameraVideoAdded)
* [`onLocalScreenShareAdded(localScreenShareAddedEvent: LocalVideoAddedEvent)`](#onLocalScreenShareAdded)
* [`onLocalCameraVideoRemoved()`](#onLocalCameraVideoRemoved)
* [`onLocalScreenShareRemoved()`](#onLocalScreenShareRemoved)
* [`onUserCameraVideoAdded(userCameraVideoAddedEvent: UserCameraVideoAddedEvent)`](#onUserCameraVideoAdded)
* [`onUserCameraVideoRemoved(userCameraVideoRemovedEvent: UserCameraVideoRemovedEvent)`](#onUserCameraVideoRemoved)
* [`onUserScreenShareAdded(userScreenShareAddedEvent: UserScreenShareAddedEvent)`](#onUserScreenShareAdded)
* [`onUserScreenShareRemoved(userScreenShareRemovedEvent: UserScreenShareRemovedEvent)`](#onUserScreenShareRemoved)
* [`onError(errorEvent: ErrorEvent)`](#onError)

<a name="onJoined"></a>

## `onJoined(joinedEvent)`

### Description

Delegate function executed when a user joins the conference room.

### Arguments

* `joinedEvent`: [`JoinedEvent`](./JoinedEvent) - Instance of the `JoinedEvent`.

### Returns

* `none`

### Example

```swift
func onJoined(joinedEvent: JoinedEvent) {
    os_log("You have joined the conference room. Number of users is: %d", joinedEvent.users.count)
}
```

<a name="onLeft"></a>

## `onLeft(leftEvent)`

### Description

Delegate function executed when a user leaves the conference room.

### Arguments

* `leftEvent`: [`LeftEvent`](./LeftEvent)  - Instance of the `LeftEvent`.

### Returns

* `none`

### Example

```swift
func onLeft(leftEvent: LeftEvent) {
    os_log("You have left the conference.")
}
```

<a name="onUserJoined"></a>

## `onUserJoined(userJoinedEvent)`

### Description

Delegate function executed when another user joins the conference room.

### Arguments

* `userJoinedEvent`: [`UserJoinedEvent`](./UserJoinedEvent) - Instance of the `UserJoinedEvent`.

### Returns

* `none`

### Example

```swift
func onUserJoined(userJoinedEvent: UserJoinedEvent) {
    os_log("User %s joined the conference.", userJoinedEvent.user.identity)
}
```

<a name="onUserLeft"></a>

## `onUserLeft(userLeftEvent)`

### Description

Delegate function executed when another user leaves the conference room.

### Arguments

* `userLeftEvent`: [`UserLeftEvent`](./UserLeftEvent) - Instance of the `UserLeftEvent`.

### Returns

* `none`

### Example

```swift
func onUserLeft(userLeftEvent: UserLeftEvent) {
    os_log("User %s left the conference.", userLeftEvent.user.identity)
}
```

<a name="onUserMuted"></a>

## `onUserMuted(userMutedEvent)`

### Description

Delegate function executed when another user mutes their audio.

### Arguments

* `userMutedEvent`: [`UserMutedEvent`](./UserMutedEvent) - Instance of the `UserMutedEvent`.

### Returns

* `none`

### Example

```swift
func onUserMuted(userMutedEvent: UserMutedEvent) {
    os_log("User %s muted.", userMutedEvent.user.identity)
}
```

<a name="onUserUnmuted"></a>

## `onUserUnmuted(userUnmutedEvent)`

### Description

Delegate function executed when another user unmutes their audio.

### Arguments

* `userUnmutedEvent`: [`UserUnmutedEvent`](./UserUnmutedEvent) - Instance of the `UserUnmutedEvent`.

### Returns

* `none`

### Example

```swift
func onUserUnmuted(userUnmutedEvent: UserUnmutedEvent) {
    os_log("User %s unmuted.", userUnmutedEvent.user.identity)
}
```

<a name="onLocalCameraVideoAdded"></a>

## `onLocalCameraVideoAdded(localCameraVideoAddedEvent)`

### Description

Delegate function executed when a user enables their camera video.

### Arguments

* `localCameraVideoAddedEvent`: [`LocalVideoAddedEvent`](./LocalVideoAddedEvent) - Instance of
  the `LocalVideoAddedEvent`.

### Returns

* `none`

### Example

```swift
func onLocalCameraVideoAdded(localCameraVideoAddedEvent: LocalVideoAddedEvent) {
    os_log("Camera video enabled.")
}
```

<a name="onLocalScreenShareAdded"></a>

## `onLocalScreenShareAdded(localScreenShareAddedEvent)`

### Description

Delegate function executed when a user starts sharing their screen.

### Arguments

* `localScreenShareAddedEvent`: [`LocalVideoAddedEvent`](./LocalVideoAddedEvent) - Instance of
  the `LocalVideoAddedEvent`.

### Returns

* `none`

### Example

```swift
func onLocalScreenShareAdded(localScreenShareAddedEvent: LocalVideoAddedEvent) {
    os_log("Screen share started.")
}
```

<a name="onLocalCameraVideoRemoved"></a>

## `onLocalCameraVideoRemoved()`

### Description

Delegate function executed when a user disables their camera video.

### Arguments

* `none`

### Returns

* `none`

### Example

```swift
func onLocalCameraVideoRemoved() {
    os_log("Camera video disabled.")
}
```

<a name="onLocalScreenShareRemoved"></a>

## `onLocalScreenShareRemoved()`

### Description

Delegate function executed when a user stops sharing their screen.

### Arguments

* `none`

### Returns

* `none`

### Example

```swift
func onLocalScreenShareRemoved() {
    os_log("Screen share stopped.")
}
```

<a name="onUserCameraVideoAdded"></a>

## `onUserCameraVideoAdded(userCameraVideoAddedEvent)`

### Description

Delegate function executed when another user enables their camera video.

### Arguments

* `userCameraVideoAddedEvent`: [`UserCameraVideoAddedEvent`](./UserCameraVideoAddedEvent) - Instance of
  the `UserCameraVideoAddedEvent`.

### Returns

* `none`

### Example

```swift
func onUserCameraVideoAdded(userCameraVideoAddedEvent: UserCameraVideoAddedEvent) {
    os_log("User %@ enabled their camera video.", userCameraVideoAddedEvent.user.identity)
}
```

<a name="onUserCameraVideoRemoved"></a>

## `onUserCameraVideoRemoved(userCameraVideoRemovedEvent)`

### Description

Delegate function executed when another user disables their camera video.

### Arguments

* `userCameraVideoRemovedEvent`: [`UserCameraVideoRemovedEvent`](./UserCameraVideoRemovedEvent) - Instance of
  the `UserCameraVideoRemovedEvent`.

### Returns

* `none`

### Example

```swift
func onUserCameraVideoRemoved(userCameraVideoRemovedEvent: UserCameraVideoRemovedEvent) {
    os_log("User %@ disabled their camera video.", userCameraVideoRemovedEvent.user.identity)
}
```

<a name="onUserScreenShareAdded"></a>

## `onUserScreenShareAdded(userScreenShareAddedEvent)`

### Description

Delegate function executed when another user starts sharing their screen.

### Arguments

* `userCameraVideoAddedEvent`: [`UserScreenShareAddedEvent`](./UserScreenShareAddedEvent) - Instance of
  the `UserScreenShareAddedEvent`.

### Returns

* `none`

### Example

```swift
func onUserScreenShareAdded(userScreenShareAddedEvent: UserScreenShareAddedEvent) {
    os_log("User %@ started sharing their screen.", userScreenShareAddedEvent.user.identity)
}
```

<a name="onUserScreenShareRemoved"></a>

## `onUserScreenShareRemoved(userScreenShareRemovedEvent)`

### Description

Delegate function executed when another user stops sharing their screen.

### Arguments

* `userScreenShareRemovedEvent`: [`UserScreenShareRemovedEvent`](./UserScreenShareRemovedEvent) - Instance of
  the `UserScreenShareRemovedEvent`.

### Returns

* `none`

### Example

```swift
func onUserScreenShareRemoved(userScreenShareRemovedEvent: UserCameraVideoRemovedEvent) {
    os_log("User %@ stopped sharing their screen.", userScreenShareRemovedEvent.user.identity)
}
```

<a name="onError"></a>

## `onError(errorEvent)`

### Description

Delegate function executed when some action during the conference call fails with an error.

### Arguments

* `errorEvent`: [`ErrorEvent`](./ErrorEvent) - Instance of the `ErrorEvent`.

### Returns

* `none`

### Example

```swift
func onError(errorEvent: ErrorEvent) {
    os_log("Conference error: %s.", errorEvent.errorCode.description)
}
```
