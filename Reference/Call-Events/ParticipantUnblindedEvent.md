- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- [`Participant`](./Participant) - Represents the participant that has been unblinded.

### Example

```swift
func onParticipantUnblinded(_ participantUnblindedEvent: ParticipantUnblindedEvent) {
    os_log("Participant %@ has been unblinded.", participantUnblindedEvent.participant.endpoint.identifier())
}
```
