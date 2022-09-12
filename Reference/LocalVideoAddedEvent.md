- [`localVideoTrack: VideoTrack`](#local-video-track)

<a name="local-video-track"></a>

## `localVideoTrack`

### Description

Getter for the `localVideoTrack` field.

### Returns

- [`VideoTrack`](./VideoTrack) - Value of the `localVideoTrack` field representing local camera or screen
  share video stream.

### Example

```swift
func onLocalCameraVideoAdded(localCameraVideoAddedEvent: LocalVideoAddedEvent) {
    let localCameraVideoTrack = localCameraVideoAddedEvent.localVideoTrack
    if let localCameraView = self.localCameraView {
      localCameraVideoTrack.addRenderer(localCameraView)
    }
}

func onLocalScreenShareAdded(localScreenShareAddedEvent: LocalVideoAddedEvent) {
    let localScreenShareVideoTrack = userCameraVideoAddedEvent.localVideoTrack
    if let localScreenShareView = self.localScreenShareView {
      localScreenShareVideoTrack.addRenderer(localScreenShareView)
    }
}
```
