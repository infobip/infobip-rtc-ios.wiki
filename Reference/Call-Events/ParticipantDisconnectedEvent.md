- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- [`Participant`](./Participant) - Represents the participant that has disconnected.

### Example

```swift
func onParticipantDisconnected(_ participantDisconnectedEvent: ParticipantDisconnectedEvent) {
    os_log("Participant %@ has disconnected.", participantDisconnectedEvent.participant.endpoint.identifier())
}
```

