* [`init(user: ConferenceUser)`](#init)
\
\
<a name="init"></a>
#### `UserLeftEvent(user)`

### Description
Creates UserLeftEvent instance.

### Arguments
* `user: ConferenceUser` - Representing user that left the conference.

### Example
```
func onUserLeft(userLeftEvent: UserLeftEvent) {
    os_log("User %@ left the conference.", userLeftEvent.user.identity)
}
```
