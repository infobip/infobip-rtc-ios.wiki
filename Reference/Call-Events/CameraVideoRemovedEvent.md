- [`reason: VideoRemovalReason`](#video-removal-reason)

\
\
<a name="video-removal-reason"></a>

## `reason`

### Description

Getter for the `reason` field.

### Returns

- [`VideoRemovalReason`](./VideoRemovalReason) - Represents the reason for the removal of video.

### Example

```swift
func onCameraVideoRemoved(_ cameraVideoRemovedEvent: CameraVideoRemovedEvent) {
    let videoRemovalReason = cameraVideoRemovedEvent.reason
    print("Camera video was removed. Reason: \(videoRemovalReason.rawValue)")
}
```
