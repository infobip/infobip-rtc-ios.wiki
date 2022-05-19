- [`camera: VideoTrack?`](#camera)
- [`screenShare: VideoTrack?`](#screenShare)

<a name="camera"></a>

## `camera`

### Description

Getter for the `camera` field.

### Returns

- `VideoTrack?`: [`VideoTrack`](./VideoTrack) - Value of the `camera` field representing camera video stream. `nil` if
  there is no camera video.

### Example

```swift
let conference = InfobipRTC.getActiveConference()
let remoteVideo = conference.remoteVideos().values.first
if let cameraVideoTrack = remoteVideo.camera, let remoteView = self.remoteView {
  cameraVideoTrack.addRenderer(remoteView)
}
```

<a name="screenShare"></a>

## `screenShare`

### Description

Getter for the `screenShare` field.

### Returns

- `VideoTrack?`: [`VideoTrack`](./VideoTrack) - Value of the `screenShare` field representing screen share video
  stream. `nil` if there is no screen share video.

### Example

```swift
let conference = InfobipRTC.getActiveConference()
let remoteVideo = conference.remoteVideos().values.first
if let screenShareVideoTrack = remoteVideo.screenShare, let remoteView = self.remoteView {
  screenShareVideoTrack.addRenderer(remoteView)
}¬
```
