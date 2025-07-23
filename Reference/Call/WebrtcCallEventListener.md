## `extends` [`CallEventListener`](./CallEventListener)

- [`onCameraVideoAdded(_ cameraVideoAddedEvent: CameraVideoAddedEvent)`](#on-camera-video-added)
- [`onCameraVideoUpdated(_ cameraVideoUpdatedEvent: CameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`onCameraVideoRemoved(_ cameraVideoRemovedEvent: CameraVideoRemovedEvent)`](#on-camera-video-removed)
- [`onScreenShareAdded(_ screenShareAddedEvent: ScreenShareAddedEvent)`](#on-screen-share-added)
- [`onScreenShareRemoved(screenShareRemovedEvent: ScreenShareRemovedEvent)`](#on-screen-share-removed)
- [`onRemoteCameraVideoAdded(_ cameraVideoAddedEvent: CameraVideoAddedEvent)`](#on-camera-video-added)
- [`onRemoteCameraVideoRemoved()`](#on-camera-video-removed)
- [`onRemoteScreenShareAdded(_ screenShareAddedEvent: ScreenShareAddedEvent)`](#on-screen-share-added)
- [`onRemoteScreenShareRemoved()`](#on-screen-share-removed)
- [`onRemoteMuted()`](#on-remote-muted)
- [`onRemoteUnmuted()`](#on-remote-unmuted)
- [`onRemoteDisconnected(_ remoteDisconnectedEvent: RemoteDisconnectedEvent)`](#on-remote-disconnected)
- [`onRemoteReconnected(_ remoteReconnectedEvent: RemoteReconnectedEvent)`](#on-remote-reconnected)
- [`onCallRecordingStarted(_ callRecordingStartedEvent: CallRecordingStartedEvent)`](#on-call-recording-started)

\
\
<a name="on-camera-video-added"></a>

## `onCameraVideoAdded(cameraVideoAddedEvent)`

### Description

Method that is triggered when camera video has been added locally on a call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event instance which contains 
the local camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-updated"></a>

## `onCameraVideoUpdated(cameraVideoUpdatedEvent)`

### Description

Method that is triggered when camera video has been updated (in any way changed) locally on a call.

### Arguments

- `cameraVideoUpdatedEvent`: [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent) - Event instance which 
contains the updated local camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-removed"></a>

## `onCameraVideoRemoved(cameraVideoRemovedEvent)`

### Description

Method that is triggered when camera video has been removed locally on a call.

### Arguments

- `cameraVideoRemovedEvent`: [`CameraVideoRemovedEvent`](./CameraVideoRemovedEvent) - Event instance which contains the
  reason for the removal of camera video.

### Returns

- `N/A`

\
\
<a name="on-screen-share-added"></a>

## `onScreenShareAdded(screenShareAddedEvent)`

### Description

Method that is triggered when screen sharing has been started locally on a call.

### Arguments

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event instance which contains 
the local screen share RTC video track.

### Returns

- `N/A`

\
\
<a name="on-screen-share-removed"></a>

## `onScreenShareRemoved(screenShareRemovedEvent)`

### Description

Method that is triggered when screen sharing has been stopped locally on a call.

### Arguments

- `screenShareRemovedEvent`: [`ScreenShareRemovedEvent`](./ScreenShareRemovedEvent) - Event instance which contains the
reason for the removal of screen share.

### Returns

- `N/A`

\
\
<a name="on-remote-camera-video-added"></a>

## `onRemoteCameraVideoAdded(cameraVideoAddedEvent)`

### Description

Method that is triggered when remote user has added their camera video.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event instance which contains 
the remote camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-remote-camera-video-removed"></a>

## `onRemoteCameraVideoRemoved()`

### Description

Method that is triggered when the remote participant has removed their camera video.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="on-remote-screen-share-added"></a>

## `onRemoteScreenShareAdded(screenShareAddedEvent)`

### Description

Method that is triggered when another participant has shared their screen to the conference.

### Arguments

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event instance which contains 
the remote screen share RTC video track.

### Returns

- `N/A`

\
\
<a name="on-remote-screen-share-removed"></a>

## `onRemoteScreenShareRemoved()`

### Description

Method that is triggered when another participant has removed their shared screen from the conference.

### Arguments

- `none`

### Returns

- `none`

\
\
<a name="on-remote-muted"></a>

## `onRemoteMuted()`

### Description

Method that is triggered when remote user has been muted in the call.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="on-remote-unmuted"></a>

## `onRemoteUnmuted()`

### Description

Method that is triggered when remote user has been unmuted in the call.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="on-remote-disconnected"></a>

## `onRemoteDisconnected(remoteDisconnectedEvent)`

### Description

Method that is triggered when remote user has disconnected from the call.

### Arguments

- `remoteDisconnectedEvent`: [`RemoteDisconnectedEvent`](./RemoteDisconnectedEvent) - Event instance which is used when remote user disconnected.
  Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-remote-reconnected"></a>

## `onRemoteReconnected(remoteReconnectedEvent)`

### Description

Method that is triggered when remote user has reconnected to the call.

### Arguments

- `remoteReconnectedEvent`: [`RemoteReconnectedEvent`](./RemoteReconnectedEvent) - Event instance which is used when remote user reconnects.
  Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-call-recording-started"></a>

## `onCallRecordingStarted(callRecordingStartedEvent)`

### Description

Method that is triggered when the call recording has been started.

### Arguments

- `callRecordingStartedEvent`: [`CallRecordingStartedEvent`](./CallRecordingStartedEvent) - Event instance which contains data about the current
  recording type in the call when the call recording is started.

### Returns

- `N/A`
