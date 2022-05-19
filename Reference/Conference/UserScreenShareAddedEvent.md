- [`user: ConferenceUser`](#user)
- [`videoTrack: VideoTrack`](#videoTrack)

<a name="user"></a>

## `user`

### Description

Getter for the `user` field.

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who started sharing their
  share.

### Example

```swift
func onUserScreenShareAdded(userScreenShareAddedEvent: UserScreenShareAddedEvent) {
    os_log("User %@ started sharing their screen.", userScreenShareAddedEvent.user.identity)
}
```

<a name="videoTrack"></a>

## `videoTrack`

### Description

Getter for the `videoTrack` field.

### Returns

- `VideoTrack`: [`VideoTrack`](./VideoTrack) - Value of the `videoTrack` field representing the user's screen share
  video stream.

### Example

```swift
func onUserScreenShareAdded(userScreenShareAddedEvent: UserScreenShareAddedEvent) {
    let videoTrack = userScreenShareAddedEvent.videoTrack
    if let remoteView = self.remoteView {
      videoTrack.addRenderer(remoteView)
    }
}
```
