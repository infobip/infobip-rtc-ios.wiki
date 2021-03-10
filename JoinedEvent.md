* [`init(users: [ConferenceUser])`](#init)
\
\
<a name="init"></a>
#### `JoinedEvent(users: [ConferenceUser])`

### Description
Creates JoinedEvent instance.

### Arguments
* `users: [ConferenceUser]` - Representing list of conference users that are already in the same conference room.

### Example
```
func onJoined(joinedEvent: JoinedEvent) {
    os_log("You have joined the conference with: %@" ,joinedEvent.users);
}
```
