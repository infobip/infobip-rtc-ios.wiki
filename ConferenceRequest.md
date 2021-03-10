* [init(_ token: String, _ conferenceId: String, _ conferenceDelegate: ConferenceDelegate)](#init)
  \
  \
  <a name="init"></a>

#### `ConferenceRequest(token, conferenceId, conferenceDelegate)`

### Description

Creates ConferenceRequest instance required for InfobipRTC conference methods.

### Arguments

* `token`: [String](https://developer.apple.com/documentation/swift/string) - Infobip RTC Auth token.
* `conferenceId`: [String](https://developer.apple.com/documentation/swift/string) - Id of the conference.
* `conferenceDelegate`: [ConferenceDelegate](./ConferenceDelegate) - Delegate used for receiving conference events.

### Returns

[`ConferenceRequest`](./ConferenceRequest) - Created instance.

### Example

```
let token = obtainToken()
let conferenceRequest = ConferenceRequest(token, conferenceId: "conference-demo", conferenceDelegate: self)

```
