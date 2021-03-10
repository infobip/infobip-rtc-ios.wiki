* [`init(identity: String)`](#init)
\
\
<a name="init"></a>

#### `UserMutedEvent(identity)`

### Description
Creates UserMutedEvent instance.

### Arguments
* `identity: String` - Representing identity of the user that muted his audio.

### Example
```
func onUserMuted(userMutedEvent: UserMutedEvent) {
    os_log("User %@ stopped sending audio.", userMutedEvent.identity)
}
```
