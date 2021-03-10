* [`id(): String`](#id)
* [`leave()`](#leave)
* [`mute(mute: Bool)`](#mute)
* [`muted(): Bool`](#muted)

\
\
<a name="id"></a>
## `id()`

### Description
Returns ID of a conference, identifier for every conference room on Infobip RTC platform.

### Arguments
none

### Returns
[`String`](https://developer.apple.com/documentation/swift/string) - Conference ID.

### Example
```
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, conferenceId: "conference-demo", conferenceDelegate: self)
let conference = InfobipRTC.joinConference(conferenceRequest)
os_log("Conference ID: %@", conference.id())
```
\
\
<a name="leave"></a>
#### `leave()`

### Description
Leaves the conference, which ends up with following events: user receiving [`LeftEvent`](./LeftEvent), and other conference call participants receive [`UserLeftEvent`](./UserLeftEvent) event.

### Arguments
none

### Returns
none

### Example
```
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, conferenceId: "conference-demo", conferenceDelegate: self)
let conference = InfobipRTC.joinConference(conferenceRequest)
conference.leave()
```
\
\
<a name="mute"></a>
#### `mute(mute)`

### Description
Toggles mute option.

### Arguments
`mute`: *Bool* - Whether conference should be muted after action or not.

### Returns
none

### Example
```
conference.mute(true)
```
\
\
<a name="muted"></a>
## `muted()`

### Description
Returns information whether audio in conference is muted or not.

### Arguments
none

### Returns
[`Bool`](https://developer.apple.com/documentation/swift/bool) - Is audio muted

### Example
```
os_log("Conference %@ muted", conference.muted() ? "is" : "is not")
```
