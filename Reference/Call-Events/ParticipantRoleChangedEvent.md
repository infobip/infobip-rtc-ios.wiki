- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- [`Participant`](./Participant) - Represents the participant whose role has changed.

### Example

```swift
func onParticipantRoleChanged(_ participantRoleChangedEvent: ParticipantRoleChangedEvent) {
    os_log("Role of participant %@ has changed to %@.", participantRoleChangedEvent.participant.endpoint.identifier(), participantRoleChangedEvent.participant.role.type.rawValue)
}
```