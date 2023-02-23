- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that stopped talking.

### Example

```swift
func onParticipantStoppedTalking(_ participantStoppedTalkingEvent: ParticipantStoppedTalkingEvent) {
    os_log("Participant %@ has stopped talking.", participantStoppedTalkingEvent.participant.endpoint.identifier())
}
```
