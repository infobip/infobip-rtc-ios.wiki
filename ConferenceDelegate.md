* [`onJoined(joinedEvent: JoinedEvent)`](#onJoined)
* [`onLeft(leftEvent: LeftEvent)`](#onLeft)
* [`onUserJoined(userJoinedEvent: UserJoinedEvent)`](#onUserJoined)
* [`onUserLeft(userLeftEvent : UserLeftEvent)`](#onUserLeft)
* [`onUserMuted(userMutedEvent : UserMutedEvent)`](#onUserMuted)
* [`onUserUnmuted(userUnmutedEvent : UserUnmutedEvent)`](#onUserUnmuted)
* [`onError(errorEvent: ErrorEvent)`](#onError)

<a name="onJoined"></a>

## `onJoined(joinedEvent)`

### Description

Delegate function executed when user joins the conference room.

### Arguments

* `joinedEvent`: [`JoinedEvent`](./JoinedEvent) - Instance of the `JoinedEvent`.

### Returns

* `none`

### Example

```swift
func onJoined(joinedEvent: JoinedEvent) {
    os_log("You have joined the conference room. Number of users is: %d", joinedEvent.users.count);
}
```

<a name="onLeft"></a>

## `onLeft(leftEvent)`

### Description

Delegate function executed when user leaves the conference room.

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
