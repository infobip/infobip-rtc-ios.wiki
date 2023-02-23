- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that has been unmuted.

### Example

```swift
func onParticipantUnmuted(_ participantUnmutedEvent: ParticipantUnmutedEvent) {
    os_log("Participant %@ has been unmuted.", participantUnmutedEvent.participant.endpoint.identifier())
}
```
