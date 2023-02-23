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
func onCameraVideoAddedEvent(_ cameraVideoAddedEvent: CameraVideoAddedEvent) {
    let localVideoTrack = cameraVideoAddedEvent.track
    if localVideoTrack != nil {
      if let localView = self.localView {
        localVideoTrack!.addRenderer(localView)
      }
    }
}
```
