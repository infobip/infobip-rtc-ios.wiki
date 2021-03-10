* [`init(user: ConferenceUser)`](#init)
\
\
<a name="init"></a>
#### `UserJoinedEvent(user)`

### Description
Creates UserJoinedEvent instance.

### Arguments
* `user: ConferenceUser` - Representing user that joined the conference.

### Example
```
func onUserJoined(userJoinedEvent: UserJoinedEvent) {
    os_log("User %@ joined the conference.", userJoinedEvent.user.identity)
}
```
