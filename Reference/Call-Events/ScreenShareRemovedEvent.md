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
func onScreenShareRemoved(_ screenShareRemovedEvent: ScreenShareRemovedEvent) {
    let videoRemovalReason = screenShareRemovedEvent.reason
    print("Screen sharing was removed. Reason: \(videoRemovalReason.rawValue)")
}
```
