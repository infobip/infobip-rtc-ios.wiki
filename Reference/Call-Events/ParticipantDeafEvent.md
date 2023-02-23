- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that has been deafened.

### Example

```swift
func onParticipantDeaf(_ participantDeafEvent: ParticipantDeafEvent) {
    os_log("Participant %@ has been deafened.", participantDeafEvent.participant.endpoint.identifier())
}
```
