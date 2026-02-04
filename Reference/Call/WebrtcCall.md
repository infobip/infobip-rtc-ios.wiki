## `extends` [`Call`](./Call)

- [`options: WebrtcCallOptions`](#options)
- [`webrtcCallEventListener: WebrtcCallEventListener?`](#webrtc-call-event-listener)
- [`remoteNetworkQualityEventListener: RemoteNetworkQualityEventListener?`](#remote-network-quality-event-listener)
- [`customData() -> CustomData`](#custom-data)
- [`cameraVideo(cameraVideo: Bool) throws -> Void`](#camera-video)
- [`screenShare(screenShare: Bool) throws -> Void`](#screen-share) *(deprecated)*
- [`startScreenShare() throws -> Void`](#start-screen-share)
- [`startScreenShare(_ screenShareOptions: ScreenShareOptions) throws -> Void`](#start-screen-share-with-options)
- [`stopScreenShare() throws -> Void`](#stop-screen-share)
- [`hasCameraVideo() -> Bool`](#has-camera-video)
- [`hasScreenShare() -> Bool`](#has-screen-share)
- [`hasRemoteCameraVideo() -> Bool`](#has-remote-camera-video)
- [`hasRemoteScreenShare() -> Bool`](#has-remote-screen-share)
- [`localCameraTrack() -> VideoTrack?`](#local-camera-track)
- [`localScreenShareTrack() -> VideoTrack?`](#local-screen-share-track)
- [`remoteCameraTrack() -> VideoTrack?`](#remote-camera-track)
- [`remoteScreenShareTrack() -> VideoTrack?`](#remote-screen-share-track)
- [`cameraOrientation(_ cameraOrientation: CameraOrientation) -> Void`](#set-camera-orientation)
- [`cameraOrientation() -> CameraOrientation`](#get-camera-orientation)
- [`pauseIncomingVideo() throws -> Void`](#pause-incoming-video)
- [`resumeIncomingVideo() throws -> Void`](#resume-incoming-video)
- [`dataChannel() -> DataChannel?`](#get-data-channel)
- [`videoFilter(_ videoFilter: VideoFilter?) -> Void`](#set-video-filter)
- [`videoFilter() -> VideoFilter?`](#get-video-filter)
- [`clearVideoFilter() -> Void`](#clear-video-filter)

\
\
<a name="options"></a>

## `options`

### Description

Read-only property representing the [call options](./WebrtcCallOptions) with which the call was started.

### Example

```swift
// Retrieve the active webrtc call and get the call options
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
let options = webrtcCall?.options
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
// Retrieve the active webrtc call
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall

// Set the webrtc call event listener to be handled by 'self'
webrtcCall?.webrtcCallEventListener = self

// Get the webrtc call event listener
let webrtcCallEventListener = webrtcCall?.webrtcCallEventListener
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
// Retrieve the active webrtc call
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall

// Set the remote network quality event listener to be handled by 'self'
webrtcCall?.remoteNetworkQualityEventListener = self

// Get the remote network quality event listener
let remoteNetworkQualityEventListener = webrtcCall?.remoteNetworkQualityEventListener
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

- [`CustomData`](./CustomData) - Value of the `customData` field that is defined as an object of key-value string pairs.

### Example

```swift
// Retrieve the active webrtc call and get the custom data
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
let customData = webrtcCall?.customData()
```

\
\
<a name="camera-video"></a>

## `cameraVideo(cameraVideo)`

### Description

Enables or disables the local participant’s camera during a call. For video calls, the camera is enabled by default.

### Arguments

- `cameraVideo`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Specifies whether the local
  participant’s camera video should be enabled (`true`) or disabled (`false`).

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why the camera toggle operation failed.

### Example

```swift
if let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall {
    do {
        // Enable camera video for the active webrtc call
        try webrtcCall.cameraVideo(cameraVideo: true)
    } catch {
       print("Error: \(error)")
   }
}
```

> **Note**
>
> When your application goes into background, due to iOS limitations of needing a UI to continue capturing video frames,
> the video capture will stop until the application is back in foreground.
> To mitigate this, when your application is in background, you should either have a floating UI component in order to
> continue capturing the video or stop the video completely.
> Below is an example of detecting when your application is in background and turning off the video.

### Example

```swift
// Observe application background notifications
NotificationCenter.default.addObserver(self, selector:#selector(appMovedToBackground), name: UIApplication.didEnterBackgroundNotification, object: nil)

@objc func appMovedToBackground() throws {
    if let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall {
        do {
            try webrtcCall.cameraVideo(cameraVideo: false)
        } catch {
           print("Error: \(error)")
       }
    }
}
```

\
\
<a name="screen-share"></a>

## `screenShare(screenShare)` *(deprecated)*

> **Deprecated**
>
> Use [`startScreenShare()`](#start-screen-share) and [`stopScreenShare()`](#stop-screen-share) instead.

> **Availability**: iOS 11.0+

### Description

Starts or stops sharing the local participant's screen with the remote peer. Must be called after receiving the
[`CallEstablishedEvent`](./CallEstablishedEvent).

### Arguments

- `screenShare`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Specifies whether screen sharing is
  enabled (`true`) or disabled (`false`).

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why the screen sharing operation failed.

### Example

```swift
if let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall {
    do {
        // Enable screen sharing for the active webrtc call
        try webrtcCall.screenShare(screenShare: true)
    } catch {
       print("Error: \(error)")
   }
}
```

\
\
<a name="start-screen-share"></a>

## `startScreenShare()`

> **Availability**: iOS 12.0+

### Description

Starts in-app screen sharing with default options. Captures only your application's content using `RPScreenRecorder`.
Must be called after receiving the [`CallEstablishedEvent`](./CallEstablishedEvent).

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why starting screen share failed.

### Example

```swift
if let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall {
    do {
        // Start in-app screen sharing
        try webrtcCall.startScreenShare()
    } catch {
        print("Error: \(error)")
    }
}
```

\
\
<a name="start-screen-share-with-options"></a>

## `startScreenShare(screenShareOptions)`

> **Availability**: iOS 12.0+

### Description

Starts screen sharing with the specified options. Supports both in-app and broadcast screen sharing modes.
Must be called after receiving the [`CallEstablishedEvent`](./CallEstablishedEvent).

For broadcast mode, this method sets up notification listeners and waits for the user to start the broadcast
via `RPSystemBroadcastPickerView`. The actual screen capture begins when the user taps the picker and starts
the broadcast.

### Arguments

- `screenShareOptions`: [`ScreenShareOptions`](./ScreenShareOptions) - Configuration for screen sharing
  including the mode (in-app or broadcast) and App Group identifier for broadcast mode.

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why starting screen share failed.

### Example

```swift
if let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall {
    do {
        // Start broadcast screen sharing (captures entire device screen)
        let options = ScreenShareOptions(mode: .broadcast, appGroup: "group.com.yourcompany.yourapp")
        try webrtcCall.startScreenShare(options)

        // Show the broadcast picker for user to start capture
        let picker = RPSystemBroadcastPickerView(frame: CGRect(x: 0, y: 0, width: 50, height: 50))
        picker.preferredExtension = "com.yourcompany.yourapp.BroadcastExtension"
        picker.showsMicrophoneButton = false
        view.addSubview(picker)
    } catch {
        print("Error: \(error)")
    }
}
```

> **Note**
>
> For broadcast screen sharing, you must:
> 1. Create a Broadcast Upload Extension target that subclasses `InfobipRTCSampleHandler`
> 2. Configure an App Group in both your main app and broadcast extension
> 3. Add `RPSystemBroadcastPickerView` to your UI for the user to start the broadcast
>
> See the [Broadcast Screen Share Setup Guide](./Broadcast-screen-share-(iOS-full-screen-share)) for detailed instructions.

\
\
<a name="stop-screen-share"></a>

## `stopScreenShare()`

> **Availability**: iOS 12.0+

### Description

Stops the current screen sharing session. For broadcast mode, this sends a stop request to the broadcast extension.

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why stopping screen share failed.

### Example

```swift
if let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall {
    do {
        try webrtcCall.stopScreenShare()
    } catch {
        print("Error: \(error)")
    }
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
// Retrieve the active webrtc call and check if local camera video is enabled
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
let hasCameraVideo = webrtcCall?.hasCameraVideo()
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
// Retrieve the active webrtc call and check if local screen sharing is enabled
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
let hasScreenShare = webrtcCall?.hasScreenShare()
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
// Retrieve the active webrtc call and check if remote camera video is present
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
let hasRemoteCameraVideo = webrtcCall?.hasRemoteCameraVideo()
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
// Retrieve the active webrtc call and check if remote screen share video is present
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
let hasRemoteScreenShare = webrtcCall?.hasRemoteScreenShare()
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
// Retrieve the active webrtc call
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall

// Check if there is a local camera track
if let localCameraTrack = webrtcCall?.localCameraTrack() {
    // If there is a local view available, add the camera track renderer to it
    if let localView = self.localView {
        localCameraTrack.addRenderer(localView)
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
// Retrieve the active webrtc call
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall

// Check if there is a local screen share track
if let localScreenShareTrack = webrtcCall?.localScreenShareTrack() {
    // If there is a local view available, add the screen share track renderer to it
    if let localView = self.localView {
        localScreenShareTrack.addRenderer(localView)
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
// Retrieve the active webrtc call
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall

// Check if there is a remote camera track
if let remoteCameraTrack = webrtcCall?.remoteCameraTrack() {
    // If there is a remote view available, add the camera track renderer to it
    if let remoteView = self.remoteView {
        remoteCameraTrack.addRenderer(remoteView)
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
// Retrieve the active webrtc call
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall

// Check if there is a remote screen share track
if let remoteScreenShareTrack = webrtcCall?.remoteScreenShareTrack() {
    // If there is a remote view available, add the screen share track renderer to it
    if let remoteView = self.remoteView {
        remoteScreenShareTrack.addRenderer(remoteView)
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
// Set the camera orientation to front for the active webrtc call
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
webrtcCall?.cameraOrientation(CameraOrientation.front)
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
// Retrieve the active webrtc call and get the camera orientation
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
let cameraOrientation = webrtcCall?.cameraOrientation()
```

\
\
<a name="pause-incoming-video"></a>

## `pauseIncomingVideo()`

### Description

Pauses the reception of incoming video from the remote participant.

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why pausing incoming video failed.

### Example

```swift
if let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall {
    do {
        // Pause the incoming video for the active webrtc call
        try webrtcCall.pauseIncomingVideo()
    } catch {
        print("Error: \(error)")
    }
}
```

\
\
<a name="resume-incoming-video"></a>

## `resumeIncomingVideo()`

### Description

Resumes the reception of incoming video from the remote participant.

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why resuming incoming video failed.

### Example

```swift
if let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall {
    do {
        // Resume the incoming video for the active webrtc call
        try webrtcCall.resumeIncomingVideo()
    } catch {
        print("Error: \(error)")
    }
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
// Retrieve the active webrtc call and get the data channel
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
let dataChannel = webrtcCall?.dataChannel()
```

\
\
<a name="set-video-filter"></a>

## `videoFilter(videoFilter?)`

### Description

This method sets the video filter to be used during the video call. Passing `nil` will remove and release any already
existing video filter.

### Arguments

- `videoFilter`: [`VideoFilter?`](./VideoFilter) - An instance of `VideoFilter`.

### Returns

- `N/A`

### Example

```swift
// Create a video filter
let videoFilter = createVideoFilter()

// Set the video filter for the active webrtc call
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
webrtcCall?.videoFilter(videoFilter)
```

\
\
<a name="get-video-filter"></a>

## `videoFilter()`

### Description

This method returns the instance of [`VideoFilter`](./VideoFilter) currently in use or `nil` if no video filter is set.

### Arguments

- `none`

### Returns

- [`VideoFilter?`](./VideoFilter) - An instance of `VideoFilter`.

### Example

```swift
// Retrieve the active webrtc call and get the video filter
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
let videoFilter = webrtcCall?.videoFilter()
```

\
\
<a name="clear-video-filter"></a>

## `clearVideoFilter()`

### Description

This convenience method removes the video filter if it is present.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
// Clear the video filter for the active webrtc call
let webrtcCall = getInfobipRTCInstance().getActiveCall() as? WebrtcCall
webrtcCall?.clearVideoFilter()
```
