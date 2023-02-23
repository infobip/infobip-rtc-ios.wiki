- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that has joined the conference

### Example

```swift
func onParticipantJoined(_ participantJoinedEvent: ParticipantJoinedEvent) {
    os_log("Participant %@ has joined the conference.", participantJoinedEvent.participant.endpoint.identifier())
}
```

