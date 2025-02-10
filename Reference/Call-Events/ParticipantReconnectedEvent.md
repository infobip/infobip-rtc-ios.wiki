- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- [`Participant`](./Participant) - Represents the participant that has reconnected.

### Example

```swift
func onParticipantReconnected(_ participantReconnectedEvent: ParticipantReconnectedEvent) {
    os_log("Participant %@ has reconnected.", participantReconnectedEvent.participant.endpoint.identifier())
}
```

