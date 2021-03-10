* [`init(identity: String)`](#init)
\
\
<a name="init"></a>

#### `UserUnmutedEvent(identity)`

### Description
Creates UserUnmutedEvent instance.

### Arguments
* `identity: String` - Representing identity of the user that unmuted his audio.

### Example
```
func onUserUnmuted(userUnmutedEvent: UserUnmutedEvent) {
    os_log("User %@ started sending audio.", userUnmutedEvent.identity)
}
```
