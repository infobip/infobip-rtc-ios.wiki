- [`track: VideoTrack`](#track)

\
\
<a name="track"></a>

## `track`

### Description

Getter for the `track` field.

### Returns

- `track`: [`VideoTrack`](./VideoTrack) - Represents the local screen share video track.

### Example

```swift
func onScreenShareAdded(_ screenShareAddedEvent: ScreenShareAddedEvent) {
    let localScreenShareTrack = screenShareAddedEvent.track
    if localScreenShareTrack != nil {
      if let localScreenShareView = self.localScreenShareView {
        localScreenShareTrack!.addRenderer(localScreenShareView)
      }
    }
}
```
