- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that has been undeafened.

### Example

```swift
func onParticipantUndeaf(_ participantUndeafEvent: ParticipantUndeafEvent) {
    os_log("Participant %@ has been undeafened.", participantUndeafEvent.participant.endpoint.identifier())
}
```
