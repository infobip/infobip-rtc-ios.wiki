- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that is trying to join the conference.

### Example

```swift
func onParticipantJoining(_ participantJoiningEvent: ParticipantJoiningEvent) {
    os_log("Participant %@ is joining the conference.", participantJoiningEvent.participant.endpoint.identifier())
}
```
