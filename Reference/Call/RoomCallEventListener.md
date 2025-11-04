- [`onRoomJoined(_ roomJoinedEvent: RoomJoinedEvent)`](#on-room-joined)
- [`onRoomLeft(_ roomLeftEvent: RoomLeftEvent)`](#on-room-left)
- [`onError(_ errorEvent: ErrorEvent)`](#on-error)
- [`onCameraVideoAdded(_ cameraVideoAddedEvent: CameraVideoAddedEvent)`](#on-camera-video-added)
- [`onCameraVideoUpdated(_ cameraVideoUpdatedEvent: CameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`onCameraVideoRemoved(_ cameraVideoRemovedEvent: CameraVideoRemovedEvent)`](#on-camera-video-removed)
- [`onScreenShareAdded(_ screenShareAddedEvent: ScreenShareAddedEvent)`](#on-screen-share-added)
- [`onScreenShareRemoved(_ screenShareRemovedEvent: ScreenShareRemovedEvent)`](#on-screen-share-removed)
- [`onParticipantJoining(_ participantJoiningEvent: ParticipantJoiningEvent)`](#on-participant-joining)
- [`onParticipantJoined(_ participantJoinedEvent: ParticipantJoinedEvent)`](#on-participant-joined)
- [`onParticipantLeft(_ participantLeftEvent : ParticipantLeftEvent)`](#on-participant-left)
- [`onParticipantCameraVideoAdded(_ participantCameraVideoAddedEvent: ParticipantCameraVideoAddedEvent)`](#on-participant-camera-video-added)
- [`onParticipantCameraVideoRemoved(_ participantCameraVideoRemovedEvent: ParticipantCameraVideoRemovedEvent)`](#on-participant-camera-video-removed)
- [`onParticipantScreenShareAdded(_ participantScreenShareAddedEvent: ParticipantScreenShareAddedEvent)`](#on-participant-screen-share-added)
- [`onParticipantScreenShareRemoved(_ participantScreenShareRemovedEvent: ParticipantScreenShareRemovedEvent)`](#on-participant-screen-share-removed)
- [`onParticipantMuted(_ participantMutedEvent: ParticipantMutedEvent)`](#on-participant-muted)
- [`onParticipantUnmuted(_ participantUnmutedEvent: ParticipantUnmutedEvent)`](#on-participant-unmuted)
- [`onParticipantDeaf(_ participantDeafEvent: ParticipantDeafEvent)`](#on-participant-deaf)
- [`onParticipantUndeaf(_ participantUndeafEvent: ParticipantUndeafEvent)`](#on-participant-undeaf)
- [`onParticipantBlinded(_ participantBlindedEvent: ParticipantBlindedEvent)`](#on-participant-blinded)
- [`onParticipantUnblinded(_ participantUnblindedEvent: ParticipantUnblindedEvent)`](#on-participant-unblinded)
- [`onParticipantStartedTalking(_ participantStartedTalkingEvent: ParticipantStartedTalkingEvent)`](#on-participant-started-talking)
- [`onParticipantStoppedTalking(_ participantStoppedTalkingEvent: ParticipantStoppedTalkingEvent)`](#on-participant-stopped-talking)
- [`onParticipantDisconnected(_ participantDisconnectedEvent: ParticipantDisconnectedEvent)`](#on-participant-disconnected)
- [`onParticipantReconnected(_ participantReconnectedEvent: ParticipantReconnectedEvent)`](#on-participant-reconnected)
- [`onReconnecting(_ callReconnectingEvent: CallReconnectingEvent)`](#on-reconnecting)
- [`onReconnected(_ callReconnectedEvent: CallReconnectedEvent)`](#on-reconnected)
- [`onRoomRecordingStarted(_ roomRecordingStartedEvent: RoomRecordingStartedEvent)`](#on-room-recording-started)
- [`onStartedTalking(_ startedTalkingEvent: StartedTalkingEvent)`](#on-started-talking)
- [`onStoppedTalking(_ stoppedTalkingEvent: StoppedTalkingEvent)`](#on-stopped-talking)
- [`onTalkingWhileMuted(_ talkingWhileMutedEvent: TalkingWhileMutedEvent)`](#on-talking-while-muted)

\
\
<a name="on-room-joined"></a>

## `onRoomJoined(roomJoinedEvent)`

### Description

Method that is triggered when user has joined a room.

### Arguments

- `roomJoinedEvent`: [`RoomJoinedEvent`](./RoomJoinedEvent) - Event instance which contains data about the room
  that has been joined. Contains data about the room id, name, and the participants already inside the room.

### Returns

- `N/A`

\
\
<a name="on-room-left"></a>

## `onRoomLeft(roomLeftEvent)`

### Description

Method that is triggered when user has left a room.

### Arguments

- `roomLeftEvent`: [`RoomLeftEvent`](./RoomLeftEvent) - Event instance which contains data about the manner in which
  the room has been left. Contains data about the error code that the room has been left with, be it no error or other.

### Returns

- `N/A`

\
\
<a name="on-error"></a>

## `onError(errorEvent)`

### Description

Method that is triggered when a call has encountered an error which does not hang up the call.

### Arguments

- `error`: [`ErrorEvent`](./ErrorEvent) - Event instance which contains data relevant to the error.

### Returns

- `N/A`

\
\
<a name="on-camera-video-added"></a>

## `onCameraVideoAdded(cameraVideoAddedEvent)`

### Description

Method that is triggered when camera video has been added locally on a call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event instance which contains the local camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-updated"></a>

## `onCameraVideoUpdated(cameraVideoUpdatedEvent)`

### Description

Method that is triggered when camera video has been updated (in any way changed) locally on a call.

### Arguments

- `cameraVideoUpdatedEvent`: [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent) - Event instance which contains the updated local camera
  RTC video track.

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

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event instance which contains the local screenshare
  RTC video track.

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
<a name="on-participant-joining"></a>

## `onParticipantJoining(participantJoiningEvent)`

### Description

Method that is triggered when another participant is joining the room.

### Arguments

- `participantJoiningEvent`: [`ParticipantJoiningEvent`](./ParticipantJoiningEvent) - Event instance which contains data about the participant
  that is currently trying to join the room.

### Returns

- `N/A`

\
\
<a name="on-participant-joined"></a>

## `onParticipantJoined(participantJoinedEvent)`

### Description

Method that is triggered when another participant has joined the room.

### Arguments

- `participantJoinedEvent`: [`ParticipantJoinedEvent`](./ParticipantJoinedEvent) - Event instance which contains data about the participant
  that has joined the room.

### Returns

- `N/A`

\
\
<a name="on-participant-left"></a>

## `onParticipantLeft(participantLeftEvent)`

### Description

Method that is triggered when another participant has left the room.

### Arguments

- `participantLeftEvent`: [`ParticipantLeftEvent`](./ParticipantLeftEvent) - Event instance which contains data about the participant
  that has left the room.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-added"></a>

## `onParticipantCameraVideoAdded(participantCameraVideoAddedEvent)`

### Description

Method that is triggered when another participant has added their camera video to the room.

### Arguments

- `participantCameraVideoAddedEvent`: [`ParticipantCameraVideoAddedEvent`](./ParticipantCameraVideoAddedEvent) -
  Event instance which contains data about the added remote camera video and which specific participant added it.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-removed"></a>

## `onParticipantCameraVideoRemoved(participantCameraVideoRemovedEvent)`

### Description

Method that is triggered when another participant has removed their camera video from the room.

### Arguments

- `participantCameraVideoRemovedEvent`: [`ParticipantCameraVideoRemovedEvent`](./ParticipantCameraVideoRemovedEvent) -
  Event instance which contains data describing which participant removed their camera video.

### Returns

- `N/A`

\
\
<a name="on-participant-screen-share-added"></a>

## `onParticipantScreenShareAdded(participantScreenShareAddedEvent)`

### Description

Method that is triggered when another participant has shared their screen to the room.

### Arguments

- `participantScreenShareAddedEvent`: [`ParticipantScreenShareAddedEvent`](./ParticipantScreenShareAddedEvent) -
  Event instance which contains data about the added remote screenshare video and which specific participant added it.

### Returns

- `N/A`

\
\
<a name="on-participant-screen-share-removed"></a>

## `onParticipantScreenShareRemoved(participantScreenShareRemovedEvent)`

### Description

Method that is triggered when another participant has removed their shared screen from the room.

### Arguments

- `participantScreenShareRemovedEvent`: [`ParticipantScreenShareRemovedEvent`](./ParticipantScreenShareRemovedEvent) -
  Event instance which contains data describing which participant removed their screenshare video.

### Returns

- `N/A`

\
\
<a name="on-participant-muted"></a>

## `onParticipantMuted(participantMutedEvent)`

### Description

Method that is triggered when another participant has been muted in the room.

### Arguments

- `participantMutedEvent`: [`ParticipantMutedEvent`](./ParticipantMutedEvent) - Event instance which contains data describing which participant
  has been muted.

### Returns

- `N/A`

\
\
<a name="on-participant-unmuted"></a>

## `onParticipantUnmuted(participantUnmutedEvent)`

### Description

Method that is triggered when another participant has been unmuted in the room.

### Arguments

- `participantUnmutedEvent`: [`ParticipantUnmutedEvent`](./ParticipantUnmutedEvent) - Event instance which contains data describing which participant
  has been unmuted.

### Returns

- `N/A`

\
\
<a name="on-participant-deaf"></a>

## `onParticipantDeaf(participantDeafEvent)`

### Description

Method that is triggered when another participant has been deafened in the room.

### Arguments

- `participantDeafEvent`: [`ParticipantDeafEvent`](./ParticipantDeafEvent) - Event instance which contains data describing which participant
  has been deafened.

### Returns

- `N/A`

\
\
<a name="on-participant-undeaf"></a>

## `onParticipantUndeaf(participantUndeafEvent)`

### Description

Method that is triggered when another participant has been undeafened in the room.

### Arguments

- `participantUndeafEvent`: [`ParticipantUndeafEvent`](./ParticipantUndeafEvent) - Event instance which contains data describing which participant
  has been undeafened.

### Returns

- `N/A`

\
\
<a name="on-participant-blinded"></a>

## `onParticipantBlinded(participantBlindedEvent)`

### Description

Method that is triggered when another participant has been blinded in the room.

### Arguments

- `participantBlindedEvent`: [`ParticipantBlindedEvent`](./ParticipantBlindedEvent) - Event instance which contains data
  describing which participant has been blinded.

### Returns

- `N/A`

\
\
<a name="on-participant-unblinded"></a>

## `onParticipantUnblinded(participantUnblindedEvent)`

### Description

Method that is triggered when another participant has been unblinded in the room.

### Arguments

- `participantUnblindedEvent`: [`ParticipantUnblindedEvent`](./ParticipantUnblindedEvent) - Event instance which
  contains data describing which participant has been unblinded.

### Returns

- `N/A`

\
\
<a name="on-participant-started-talking"></a>

## `onParticipantStartedTalking(participantStartedTalkingEvent)`

### Description

Method that is triggered when another participant starts talking in the room.

### Arguments

- `participantStartedTalkingEvent`: [`ParticipantStartedTalkingEvent`](./ParticipantStartedTalkingEvent) - Event instance which contains data
  which participant has started talking.

### Returns

- `N/A`

\
\
<a name="on-participant-stopped-talking"></a>

## `onParticipantStoppedTalking(participantStoppedTalkingEvent)`

### Description

Method that is triggered when another participant stops talking in the room.

### Arguments

- `participantStoppedTalkingEvent`: [`ParticipantStoppedTalkingEvent`](./ParticipantStoppedTalkingEvent) - Event instance which contains data
  which participant has stopped talking.

### Returns

- `N/A`

\
\
<a name="on-participant-disconnected"></a>

## `onParticipantDisconnected(participantDisconnectedEvent)`

### Description

Method that is triggered when another participant disconnects from the room.

### Arguments

- `participantDisconnectedEvent`: [`ParticipantDisconnectedEvent`](./ParticipantDisconnectedEvent) - Event instance which contains data about
  the participant who disconnected.

### Returns

- `N/A`

\
\
<a name="on-participant-reconnected"></a>

## `onParticipantReconnected(participantReconnectedEvent)`

### Description

Method that is triggered when another participant reconnects to the room.

### Arguments

- `participantReconnectedEvent`: [`ParticipantReconnectedEvent`](./ParticipantReconnectedEvent) - Event instance which contains data about
  the participant who reconnected.

### Returns

- `N/A`

\
\
<a name="on-reconnecting"></a>

## `onReconnecting(callReconnectingEvent)`

### Description

Method that is triggered when the room call initiates the reconnecting process.

### Arguments

- `callReconnectingEvent`: [`callReconnectingEvent`](./CallReconnectingEvent) - Event instance which is used when the room call initiates the reconnecting process.
  Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-reconnected"></a>

## `onReconnected(callReconnectedEvent)`

### Description

Method that is triggered when the room call has been successfully reconnected.

### Arguments

- `callReconnectedEvent`: [`callReconnectedEvent`](./CallReconnectedEvent) - Event instance which is used when the room call has been reconnected.
  Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-room-recording-started"></a>

## `onRoomRecordingStarted(roomRecordingStartedEvent)`

### Description

Method that is triggered when the room recording has been started.

### Arguments

- `roomRecordingStartedEvent`: [`RoomRecordingStartedEvent`](./RoomRecordingStartedEvent) - Event instance which contains data about the current
  recording type in the room when the room recording is started.

### Returns

- `N/A`

\
\
<a name="on-started-talking"></a>

## `onStartedTalking(startedTalkingEvent)`

### Description

Method that is triggered when a local participant starts talking.

### Arguments

- `startedTalkingEvent`: [`StartedTalkingEvent`](./StartedTalkingEvent) - Event instance which is used when local
  participant starts talking. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-stopped-talking"></a>

## `onStoppedTalking(stoppedTalkingEvent)`

### Description

Method that is triggered when a local participant stops talking.

### Arguments

- `stoppedTalkingEvent`: [`StoppedTalkingEvent`](./StoppedTalkingEvent) - Event instance which is used when local
  participant stops talking. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-talking-while-muted"></a>

## `onTalkingWhileMuted(talkingWhileMutedEvent)`

### Description

Method that is triggered when a local participant starts talking while muted.

### Arguments

- `talkingWhileMutedEvent`: [`TalkingWhileMutedEvent`](./TalkingWhileMutedEvent) - Event instance which is used when local
  participant starts talking while muted. Does not contain any additional data.

### Returns

- `N/A`
