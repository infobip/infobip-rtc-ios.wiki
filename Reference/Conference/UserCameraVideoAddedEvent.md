- [`user: ConferenceUser`](#user)
- [`videoTrack: VideoTrack`](#videoTrack)

<a name="user"></a>

## `user`

### Description

Getter for the `user` field.

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who turned on their camera.

### Example

```swift
func onUserCameraVideoAdded(userCameraVideoAddedEvent: UserCameraVideoAddedEvent) {
    os_log("User %@ enabled their camera video.", userCameraVideoAddedEvent.user.identity)
}
```

<a name="videoTrack"></a>

## `videoTrack`

### Description

Getter for the `videoTrack` field.

### Returns

- `VideoTrack`: [`VideoTrack`](./VideoTrack) - Value of the `videoTrack` field representing user's camera video stream.

### Example

```swift
func onUserCameraVideoAdded(userCameraVideoAddedEvent: UserCameraVideoAddedEvent) {
    let videoTrack = userCameraVideoAddedEvent.videoTrack
    if let remoteView = self.remoteView {
      videoTrack.addRenderer(remoteView)
    }
}
```
