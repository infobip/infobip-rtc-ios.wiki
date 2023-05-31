- [`camera: VideoTrack?`](#camera)
- [`screenShare: VideoTrack?`](#screen-share)

<a name="camera"></a>

## `camera`

### Description

Read-only property containing the camera [video track](./VideoTrack). `nil` if there is no camera video.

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

Read-only property containing the screen share [video track](./VideoTrack). `nil` if there is no screen share video.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let roomCall = infobipRTC.getActiveRoomCall()
let remoteVideo = roomCall.remoteVideos().values.first
if let screenShareVideoTrack = remoteVideo.screenShare, let remoteView = self.remoteView {
  screenShareVideoTrack.addRenderer(remoteView)
}¬
```
