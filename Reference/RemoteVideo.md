- [`camera: VideoTrack?`](#camera)
- [`screenShare: VideoTrack?`](#screen-share)

<a name="camera"></a>

## `camera`

### Description

Getter for the `camera` field.

### Returns

- [`VideoTrack?`](./VideoTrack) - Value of the `camera` field representing camera video stream. `nil` if
  there is no camera video.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
let remoteVideo = roomCall.remoteVideos().values.first
if let cameraVideoTrack = remoteVideo.camera, let remoteView = self.remoteView {
  cameraVideoTrack.addRenderer(remoteView)
}
```

<a name="screen-share"></a>

## `screenShare`

### Description

Getter for the `screenShare` field.

### Returns

- [`VideoTrack?`](./VideoTrack) - Value of the `screenShare` field representing screen share video
  stream. `nil` if there is no screen share video.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
let remoteVideo = roomCall.remoteVideos().values.first
if let screenShareVideoTrack = remoteVideo.screenShare, let remoteView = self.remoteView {
  screenShareVideoTrack.addRenderer(remoteView)
}¬
```
