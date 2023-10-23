## `extends` [`Call`](./Call)

- [`options: WebrtcCallOptions`](#options)
- [`webrtcCallEventListener: WebrtcCallEventListener?`](#webrtc-call-event-listener)
- [`remoteNetworkQualityEventListener: RemoteNetworkQualityEventListener?`](#remote-network-quality-event-listener)
- [`customData() -> CustomData`](#custom-data)
- [`cameraVideo(cameraVideo: Bool) -> Void`](#camera-video)
- [`screenShare(screenShare: Bool) -> Void`](#screen-share)
- [`hasCameraVideo() -> Bool`](#has-camera-video)
- [`hasScreenShare() -> Bool`](#has-screen-share)
- [`hasRemoteCameraVideo() -> Bool`](#has-remote-camera-video)
- [`hasRemoteScreenShare() -> Bool`](#has-remote-screen-share)
- [`localCameraTrack() -> VideoTrack?`](#local-camera-track)
- [`localScreenShareTrack() -> VideoTrack?`](#local-screen-share-track)
- [`remoteCameraTrack() -> VideoTrack?`](#remote-camera-track)
- [`remoteScreenShareTrack() -> VideoTrack?`](#remote-screen-share-track)
- [`cameraOrientation(_ cameraOrientation: CameraOrientation) -> Void)`](#set-camera-orientation)
- [`cameraOrientation() -> CameraOrientation`](#get-camera-orientation)
- [`pauseIncomingVideo() throws -> Void`](#pause-incoming-video)
- [`resumeIncomingVideo() throws -> Void`](#resume-incoming-video)
- [`dataChannel() -> DataChannel?`](#get-data-channel)

\
\
<a name="options"></a>

## `options`

### Description

Read-only property representing the [call options](./WebrtcCallOptions) with which the call was started.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  let options = webrtcCall.options
}
```

\
\
<a name="webrtc-call-event-listener"></a>

## `webrtcCallEventListener`

### Description

Getter for the `webrtcCallEventListener` field.

### Returns

- [`WebrtcCallEventListener`](./WebrtcCallEventListener) - Value of the `webrtcCallEventListener` field representing the
  event handler for WebRTC call events.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  webrtcCall.webrtcCallEventListener = self
}
```

\
\
<a name="remote-network-quality-event-listener"></a>

## `remoteNetworkQualityEventListener`

### Description

Writable property representing the [event listener](./RemoteNetworkQualityEventListener) for remote participant's
network quality events.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  webrtcCall.remoteNetworkQualityEventListener = self
}
```

\
\
<a name="custom-data"></a>

## `customData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`CustomData`] - Value of the `customData` field that is defined as an object of key-value string pairs.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  os_log("Custom data: %d", webrtcCall.customData())
}
```

\
\
<a name="camera-video"></a>

## `cameraVideo(cameraVideo)`

### Description

Controls whether camera video should be shared with the remote peer. When making a video call, it is enabled by default.

### Arguments

- `cameraVideo`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if camera video should be
  shared, otherwise `false`.

### Returns

- `none`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  webrtcCall.cameraVideo(cameraVideo: true)
}
```

\
\
<a name="screen-share"></a>

## `screenShare(screenShare)`

### Description

Controls whether the screen should be shared with the remote peer. This method is available only on iOS 11 or later.

### Arguments

- `screenShare`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if screen should be shared,
  otherwise `false`.

### Returns

- `none`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  webrtcCall.screenShare(screenShare: true)
}
```

\
\
<a name="has-camera-video"></a>

## `hasCameraVideo()`

### Description

Returns information whether the call has local camera video.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the call has local camera video, otherwise
  `false`.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  os_log("Call has local camera video: %@", webrtcCall.hasLocalVideo())
}
```

\
\
<a name="has-screen-share"></a>

## `hasScreenShare()`

### Description

Returns information whether the call has local screen share.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the call has local screen share, otherwise
  `false`.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  os_log("Call has local screen share: %@", webrtcCall.hasScreenShare())
}
```

\
\
<a name="has-remote-camera-video"></a>

## `hasRemoteCameraVideo()`

### Description

Returns information whether the call has remote camera video.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the call has remote camera video,
  otherwise `false`.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  os_log("Call has remote camera video: %@", webrtcCall.hasRemoteCameraVideo())
}
```

\
\
<a name="has-remote-screen-share"></a>

## `hasRemoteScreenShare()`

### Description

Returns information whether the call has remote screen share.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the call has remote screen share,
  otherwise `false`.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  os_log("Call has remote screen share: %@", webrtcCall.hasRemoteScreenShare())
}
```

\
\
<a name="local-camera-track"></a>

## `localCameraTrack()`

### Description

Returns local camera track.

### Arguments

- `none`

### Returns

- [`VideoTrack?`](./VideoTrack) - Video track representing local camera stream. `nil` if there is no local camera video.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  if let localCameraTrack = webrtcCall.localCameraTrack() {
    if let localView = self.localView {
      localCameraTrack.addRenderer(localView)
    }
  }
}
```

\
\
<a name="local-screen-share-track"></a>

## `localScreenShareTrack()`

### Description

Returns local screen share track.

### Arguments

- `none`

### Returns

- [`VideoTrack?`](./VideoTrack) - Video track representing local screen share stream. `nil` if there is no local screen
  share.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  if let localScreenShareTrack = webrtcCall.localScreenShareTrack() {
    if let localView = self.localView {
      localScreenShareTrack.addRenderer(localView)
    }
  }
}
```

\
\
<a name="remote-camera-track"></a>

## `remoteCameraTrack()`

### Description

Returns remote camera track.

### Arguments

- `none`

### Returns

- [`VideoTrack?`](./VideoTrack) - Video track representing remote camera stream. `nil` if there is no remote camera
  video.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  if let remoteCameraTrack = webrtcCall.remoteCameraTrack() {
    if let remoteView = self.remoteView {
      remoteCameraTrack.addRenderer(remoteView)
    }
  }
}
```

\
\
<a name="remote-screen-share-track"></a>

## `remoteScreenShareTrack()`

### Description

Returns remote screen share track.

### Arguments

- `none`

### Returns

- [`VideoTrack?`](./VideoTrack) - Video track representing remote screen share stream. `nil` if there is no remote
  screen share video.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  if let remoteScreenShareTrack = webrtcCall.remoteScreenShareTrack() {
    if let remoteView = self.remoteView {
      remoteScreenShareTrack.addRenderer(remoteView)
    }
  }
}
```

\
\
<a name="set-camera-orientation"></a>

## `cameraOrientation(cameraOrientation)`

### Description

Change the local camera facing mode. No action will be performed if the current camera facing mode is the same as the
requested one. Default is `front`.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Camera facing mode.

### Returns

- `none`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  webrtcCall.cameraOrientation(CameraOrientation.front)
}
```

\
\
<a name="get-camera-orientation"></a>

## `cameraOrientation()`

### Description

Returns the current camera facing mode.

### Arguments

- `none`

### Returns

- [`CameraOrientation`](./CameraOrientation) - Camera facing mode.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  os_log("Camera facing mode: %s", webrtcCall.cameraOrientation().rawValue)
}
```

\
\
<a name="pause-incoming-video"></a>

## `pauseIncomingVideo()`

### Description

Pauses incoming video media.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  webrtcCall.pauseIncomingVideo()
}
```

\
\
<a name="resume-incoming-video"></a>

## `resumeIncomingVideo()`

### Description

Resumes incoming video media.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  webrtcCall.resumeIncomingVideo()
}
```

\
\
<a name="get-data-channel"></a>

## `dataChannel()`

### Description

Returns an instance of the data channel used to send data.

### Arguments

- `none`

### Returns

- [`DataChannel?`](./DataChannel) - Instance of the data channel. `nil` if the data channel usage is not enabled.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let webrtcCall = infobipRTC.getActiveCall() as? WebrtcCall {
  if let dataChannel = webrtcCall.dataChannel() {
   // send text
  }
}
```
