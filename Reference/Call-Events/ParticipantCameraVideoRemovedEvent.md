- [`participant: Participant`](#participant)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that removed their camera video.

### Example

```swift
func onParticipantCameraVideoRemoved(_ participantCameraVideoRemovedEvent: ParticipantCameraVideoRemovedEvent) {
    os_log("%s removed a camera video.", participantCameraVideoRemovedEvent.participant.endpoint.identifier())
}
```