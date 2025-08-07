- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- [`Participant`](./Participant) - Represents the participant that has been blinded.

### Example

```swift
func onParticipantBlinded(_ participantBlindedEvent: ParticipantBlindedEvent) {
    os_log("Participant %@ has been blinded.", participantBlindedEvent.participant.endpoint.identifier())
}
```
