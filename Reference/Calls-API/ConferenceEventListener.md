- [`void onRinging(CallRingingEvent callRingingEvent)`](#on-ringing)
- [`void onEarlyMedia(CallEarlyMediaEvent callEarlyMediaEvent)`](#on-early-media)
- [`void onEstablished(CallEstablishedEvent callEstablishedEvent)`](#on-established)
- [`void onHangup(CallHangupEvent callHangupEvent)`](#on-hangup)
- [`void onError(ErrorEvent errorEvent)`](#on-error)
- [`void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`](#on-camera-video-added)
- [`void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`void onCameraVideoRemoved()`](#on-camera-video-removed)
- [`void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`](#on-screen-share-added)
- [`void onScreenShareRemoved()`](#on-screen-share-removed)
- [`void onConferenceJoined(ConferenceJoinedEvent conferenceJoinedEvent)`](#on-conference-joined)
- [`void onConferenceLeft(ConferenceLeftEvent conferenceLeftEvent)`](#on-conference-left)
- [`void onParticipantJoining(ParticipantJoiningEvent participantJoiningEvent)`](#on-participant-joining)
- [`void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent)`](#on-participant-joined)
- [`void onParticipantLeft(ParticipantLeftEvent participantLeftEvent)`](#on-participant-left)
- [`void onParticipantCameraVideoAdded(ParticipantCameraVideoAddedEvent participantCameraVideoAddedEvent)`](#on-participant-camera-video-added)
- [`void onParticipantCameraVideoRemoved(ParticipantCameraVideoRemovedEvent participantCameraVideoRemovedEvent)`](#on-participant-camera-video-removed)
- [`void onParticipantScreenShareAdded(ParticipantScreenShareAddedEvent participantScreenShareAddedEvent)`](#on-participant-screen-share-added)
- [`void onParticipantScreenShareRemoved(ParticipantScreenShareRemovedEvent participantScreenShareRemovedEvent)`](#on-participant-screen-share-removed)
- [`void onParticipantMuted(ParticipantMutedEvent participantMutedEvent)`](#on-participant-muted)
- [`void onParticipantUnmuted(ParticipantUnmutedEvent participantUnmutedEvent)`](#on-participant-unmuted)
- [`void onParticipantDeaf(ParticipantDeafEvent participantDeafEvent)`](#on-participant-deaf)
- [`void onParticipantUndeaf(ParticipantUndeafEvent participantUndeafEvent)`](#on-participant-undeaf)
\
\
<a name="on-ringing"></a>

## `void onRinging(CallRingingEvent callRingingEvent)`

### Description

Method that is triggered when a call is ringing

### Arguments

- `callRingingEvent`: [`CallRingingEvent`](./CallRingingEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-early-media"></a>

## `void onEarlyMedia(CallEarlyMediaEvent callEarlyMediaEvent)`

### Description

Method that is triggered when there is media to be played before establishing a call.

### Arguments

- `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-established"></a>

## `void onEstablished(CallEstablishedEvent callEstablishedEvent)`

### Description

Method that is triggered when a call is established.

### Arguments

- `callEstablishedEvent`: [`CallEstablishedEvent`](./CallEstablishedEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-hangup"></a>

## `void onHangup(CallHangupEvent callHangupEvent)`

### Description

Method that is triggered when a call has been hung up.
This covers both normal hang up and when a call has been hung up because of an error.

### Arguments

- `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-error"></a>

## `void onError(ErrorEvent errorEvent)`

### Description

Method that is triggered when a call has encountered an error which does not hang up the call.

### Arguments

- `errorEvent`: [`ErrorEvent`](./ErrorEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-camera-video-added"></a>

## `void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`

### Description

Method that is triggered when camera video has been added locally on a call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-camera-video-updated"></a>

## `void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent)`

### Description

Method that is triggered when camera video has been updated (in any way changed) locally on a call.

### Arguments

- `cameraVideoUpdatedEvent`: [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-camera-video-removed"></a>

## `void onCameraVideoRemoved()`

### Description

Method that is triggered when camera video has been removed locally on a call.

### Arguments

- `none`

### Returns

- `none`
\
\
<a name="on-screen-share-added"></a>

## `void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`

### Description

Method that is triggered when screen sharing has been started locally on a call.

### Arguments

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-screen-share-removed"></a>

## `void onScreenShareRemoved()`

### Description

Method that is triggered when screen sharing has been stopped locally on a call.

### Arguments

- `none`

### Returns

- `none`
\
\
<a name="on-conference-joined"></a>

## `void onConferenceJoined(ConferenceJoinedEvent conferenceJoinedEvent)`

### Description

Method that is triggered when the call has been added into a conference.

### Arguments

- `conferenceJoinedEvent`: [`ConferenceJoinedEvent`](./ConferenceJoinedEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-conference-left"></a>

## `void onConferenceLeft(ConferenceLeftEvent conferenceLeftEvent)`

### Description

Method that is triggered when the call has been removed from a conference.

### Arguments

- `conferenceLeftEvent`: [`ConferenceLeftEvent`](./ConferenceLeftEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-joining"></a>

## `void onParticipantJoining(ParticipantJoiningEvent participantJoiningEvent)`

### Description

Method that is triggered when another participant is being added to the conference.

### Arguments

- `participantJoiningEvent`: [`ParticipantJoiningEvent`](./ParticipantJoiningEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-joined"></a>

## `void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent)`

### Description

Method that is triggered when another participant has been added to the conference.

### Arguments

- `participantJoinedEvent`: [`ParticipantJoinedEvent`](./ParticipantJoinedEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-left"></a>

## `void onParticipantLeft(ParticipantLeftEvent participantLeftEvent)`

### Description

Method that is triggered when another participant has left the conference.

### Arguments

- `participantLeftEvent`: [`ParticipantLeftEvent`](./ParticipantLeftEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-camera-video-added"></a>

## `void onParticipantCameraVideoAdded(ParticipantCameraVideoAddedEvent participantCameraVideoAddedEvent)`

### Description

Method that is triggered when another participant has added their camera video to the conference.

### Arguments

- `participantCameraVideoAddedEvent`: [`ParticipantCameraVideoAddedEvent`](./ParticipantCameraVideoAddedEvent) -
Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-camera-video-removed"></a>

## `void onParticipantCameraVideoRemoved(ParticipantCameraVideoRemovedEvent participantCameraVideoRemovedEvent)`

### Description

Method that is triggered when another participant has removed their camera video from the conference.

### Arguments

- `participantCameraVideoRemovedEvent`: [`ParticipantCameraVideoRemovedEvent`](./ParticipantCameraVideoRemovedEvent) -
Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-screen-share-added"></a>

## `void onParticipantScreenShareAdded(ParticipantScreenShareAddedEvent participantScreenShareAddedEvent)`

### Description

Method that is triggered when another participant has shared their screen to the conference.

### Arguments

- `participantScreenShareAddedEvent`: [`ParticipantScreenShareAddedEvent`](./ParticipantScreenShareAddedEvent) -
Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-screen-share-removed"></a>

## `void onParticipantScreenShareRemoved(ParticipantScreenShareRemovedEvent participantScreenShareRemovedEvent)`

### Description

Method that is triggered when another participant has removed their shared screen from the conference.

### Arguments

- `participantScreenShareRemovedEvent`: [`ParticipantScreenShareRemovedEvent`](./ParticipantScreenShareRemovedEvent) -
Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-muted"></a>

## `void onParticipantMuted(ParticipantMutedEvent participantMutedEvent)`

### Description

Method that is triggered when another participant has been muted in the conference.

### Arguments

- `participantMutedEvent`: [`ParticipantMutedEvent`](./ParticipantMutedEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-unmuted"></a>

## `void onParticipantUnmuted(ParticipantUnmutedEvent participantUnmutedEvent)`

### Description

Method that is triggered when another participant has been unmuted in the conference.

### Arguments

- `participantUnmutedEvent`: [`ParticipantUnmutedEvent`](./ParticipantUnmutedEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-deaf"></a>

## `void onParticipantDeaf(ParticipantDeafEvent participantDeafEvent)`

### Description

Method that is triggered when another participant has been deafened in the conference.

### Arguments

- `participantDeafEvent`: [`ParticipantDeafEvent`](./ParticipantDeafEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-participant-undeaf"></a>

## `void onParticipantUndeaf(ParticipantUndeafEvent participantUndeafEvent)`

### Description

Method that is triggered when another participant has been undeafened in the conference.

### Arguments

- `participantUndeafEvent`: [`ParticipantUndeafEvent`](./ParticipantUndeafEvent) - Event instance with all relevant data.

### Returns

- `none`
