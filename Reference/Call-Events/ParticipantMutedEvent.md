- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that has been muted.

### Example

```swift
func onParticipantMuted(_ participantMutedEvent: ParticipantMutedEvent) {
    os_log("Participant %@ has been muted.", participantMutedEvent.participant.endpoint.identifier())
}
```
