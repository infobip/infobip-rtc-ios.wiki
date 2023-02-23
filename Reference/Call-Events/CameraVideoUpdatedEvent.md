- [`track: VideoTrack`](#track)

\
\
<a name="track"></a>

## `track`

### Description

Getter for the `track` field.

### Returns

- `track`: [`VideoTrack`](./VideoTrack) - Represents the local camera video track.

### Example

```swift
func onCameraVideoUpdated(_ cameraVideoUpdatedEvent: CameraVideoUpdatedEvent) {
    let localVideoTrack = cameraVideoUpdatedEvent.track
    if localVideoTrack != nil {
      if let localView = self.localView {
        localVideoTrack!.addRenderer(localView)
      }
    }
}
```
