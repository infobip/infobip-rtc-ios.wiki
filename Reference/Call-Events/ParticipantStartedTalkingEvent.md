- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that started talking.

### Example

```swift
func onParticipantStartedTalking(_ participantStartedTalkingEvent: ParticipantStartedTalkingEvent) {
    os_log("Participant %@ has started talking.", participantStartedTalkingEvent.participant.endpoint.identifier())
}
```
