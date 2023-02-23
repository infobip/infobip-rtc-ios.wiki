- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that removed their screen share video.

### Example

```swift
func onParticipantScreenShareRemoved(_ participantScreenShareRemovedEvent: ParticipantScreenShareRemovedEvent) {
    os_log("%s removed a screen share.", participantScreenShareRemovedEvent.participant.endpoint.identifier())
}
```
