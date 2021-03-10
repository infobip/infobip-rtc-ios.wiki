* [`init(identity: String, displayName: String?, muted: Bool)`](#init)
\
\
<a name="init"></a>
#### `User(identity, displayName?, muted)`

### Description
Creates ConferenceUser instance used for `JoinedEvent`, `UserJoinedEvent` and `UserLeftEvent` objects.

### Arguments
* `identity: String` - Representing identity of the conference participant.
* `displayName: String?` - Representing what should be displayed on a device of other conference participants.
* `muted: Bool` - Representing information is user muted. It is `false` by default.

### Example
```
let conferenceUser = ConferenceUser(identity: "Alice", displayName: "Alice Jones", muted: true)
```
