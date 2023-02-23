- [`participant: Participant`](#participant)
- [`videoTrack: VideoTrack`](#track)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that turned on their screen share video.

### Example

```swift
func onParticipantScreenShareAdded(_ participantScreenShareAddedEvent: ParticipantScreenShareAddedEvent) {
    os_log("%s added a screen share.", participantScreenShareAddedEvent.participant.endpoint.identifier())
}
```

\
\
<a name="track"></a>

## `track`

### Description

Getter for the `track` field.

### Returns

- `track`: [`VideoTrack`](./VideoTrack) - Represents the participant's screen share track that was added.

### Example

```swift
func onParticipantScreenShareAdded(_ participantScreenShareAddedEvent: ParticipantScreenShareAddedEvent) {
    let remoteScreenShareTrack = participantScreenShareAddedEvent.track
    if remoteScreenShareTrack != nil {
      if let remoteScreenShareView = self.remoteScreenShareView {
        remoteScreenShareTrack!.addRenderer(remoteScreenShareView)
      }
    }
}
```
