- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that left the conference.

### Example

```swift
func onParticipantLeft(_ participantLeftEvent: ParticipantLeftEvent) {
    os_log("Participant %@ has left the conference.", participantLeftEvent.participant.endpoint.identifier())
}
```
