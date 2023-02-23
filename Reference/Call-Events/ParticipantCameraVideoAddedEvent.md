- [`participant: Participant`](#participant)
- [`track: VideoTrack`](#track)

\
\
<a name="participant"></a>

## `participant`

### Description

Getter for the `participant` field.

### Returns

- `participant`: [`Participant`](./Participant) - Represents the participant that turned on their camera video.

### Example

```swift
func onParticipantCameraVideoAdded(_ participantCameraVideoAddedEvent: ParticipantCameraVideoAddedEvent) {
    os_log("%s added a camera video.", participantCameraVideoAddedEvent.participant.endpoint.identifier())
}
```

\
\
<a name="track"></a>

## `track`

### Description

Getter for the `track` field.

### Returns

- `track`: [`VideoTrack`](./VideoTrack) - Represents the participant's camera video track that was added.

### Example

```swift
func onParticipantCameraVideoAdded(_ participantCameraVideoAddedEvent: ParticipantCameraVideoAddedEvent) {
    let remoteCameraVideoTrack = participantCameraVideoAddedEvent.track
    if remoteCameraVideoTrack != nil {
      if let remoteCameraVideoView = self.remoteCameraVideoView {
        remoteCameraVideoTrack!.addRenderer(remoteCameraVideoView)
      }
    }
}
```
