* [onJoined(joinedEvent: JoinedEvent)](#onJoined)
* [onLeft(leftEvent: LeftEvent)](#onLeft)
* [onUserJoined(userJoinedEvent: UserJoinedEvent)](#onUserJoined)
* [onUserLeft(userLeftEvent : UserLeftEvent)](#onUserLeft)
* [onUserMuted(userMutedEvent : UserMutedEvent)](#onUserMuted)
* [onUserUnmuted(userUnmutedEvent : UserUnmutedEvent)](#onUserUnmuted)
* [onError(errorEvent: ErrorEvent)](#onError)
\
\
<a name="onJoined"></a>
#### `onJoined(joinedEvent)`

### Description
Delegate function executed when user enters the conference room.

### Parameters
* `joinedEvent`: [*joinedEvent*](./JoinedEvent) - Event instance with `users` field, a list with already joined conference users.

### Returns
* `none`

### Example
```
func onJoined(joinedEvent: JoinedEvent) {
    os_log("You have joined the conference with: %@" ,joinedEvent.users);
}
```
\
\
<a name="onLeft"></a>
#### `onLeft(leftEvent)`

### Description
Delegate function executed when user left the room.

### Parameters
* `leftEvent`: [*leftEvent*](./LeftEvent)

### Returns
* `none`

### Example
```
func onLeft(leftEvent: LeftEvent) {
    os_log("You have left the conference.")
}
```
\
\
<a name="onUserJoined"></a>
#### `onUserJoined(userJoinedEvent)`

### Description
Delegate function executed when another user joined the conference room.

### Parameters
* `userJoinedEvent`: [*userJoinedEvent*](./UserJoinedEvent) - Event instance with all relevant data about user that joined the conference.

### Returns
* `none`

### Example
```
func onUserJoined(userJoinedEvent: UserJoinedEvent) {
    os_log("User %@ joined the conference.", userLeftEvent.user.identity)
}
```
\
\
<a name="onUserLeft"></a>
#### `onUserLeft(userLeftEvent)`

### Description
Delegate function executed when another user left the conference room.

### Parameters
* `userLeftEvent`: [*userLeftEvent*](./UserLeftEvent) - Event instance with all relevant data about user that left the conference.

### Returns
* `none`

### Example
```
func onUserLeft(userLeftEvent: UserLeftEvent) {
    os_log("User %@ left the conference.", userLeftEvent.user.identity)
}
```
\
\
<a name="onUserMuted"></a>
#### `onUserMuted(userMutedEvent)`

### Description
Delegate function executed when another user muted his audio.

### Parameters
* `userMutedEvent`: [*userMutedEvent*](./UserMutedEvent) - Event instance with all relevant data about user that muted his audio.

### Returns
* `none`

### Example
```
func onUserMuted(userMutedEvent: UserMutedEvent) {
    os_log("User %@ muted.", userLeftEvent.identity)
}
```
\
\
<a name="onUserUnmuted"></a>
#### `onUserUnmuted(userUnmutedEvent)`

### Description
Delegate function executed when another user unmuted his audio.

### Parameters
* `userUnmutedEvent`: [*userUnmutedEvent*](./UserUnmutedEvent) - Event instance with all relevant data about user that unmuted his audio.

### Returns
* `none`

### Example
```
func onUserUnmuted(userUnmutedEvent: UserUnmutedEvent) {
    os_log("User %@ unmuted.", userLeftEvent.identity)
}
```
\
\
<a name="onError"></a>
#### `onError(errorEvent)`

### Description
Method that fires when conference call fails with an error.

### Parameters
* `errorEvent`: [*errorEvent*](./ErrorEvent)

### Returns
* `none`

### Example
```
func onError(errorEvent: ErrorEvent) {
    os_log("Conference error!")
}
```
