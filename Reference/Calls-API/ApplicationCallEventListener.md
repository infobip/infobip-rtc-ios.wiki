- [`onRinging(_ callRingingEvent: CallRingingEvent)`](#on-ringing)
- [`onEarlyMedia(_ callEarlyMediaEvent: CallEarlyMediaEvent)`](#on-early-media)
- [`onEstablished(_ callEstablishedEvent: CallEstablishedEvent)`](#on-established)
- [`onHangup(_ callHangupEvent: CallHangupEvent)`](#on-hangup)
- [`onError(error: ErrorEvent)`](#on-error)
- [`onCameraVideoAdded(cameraVideoAddedEvent: CameraVideoAddedEvent)`](#on-camera-video-added)
- [`onCameraVideoUpdated(cameraVideoUpdatedEvent: CameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`onCameraVideoRemoved()`](#on-camera-video-removed)
- [`onScreenShareAdded(screenShareAddedEvent: ScreenShareAddedEvent)`](#on-screen-share-added)
- [`onScreenShareRemoved()`](#on-screen-share-removed)
- [`onConferenceJoined(conferenceJoinedEvent: ConferenceJoinedEvent)`](#on-conference-joined)
- [`onConferenceLeft(conferenceLeftEvent: ConferenceLeftEvent)`](#on-conference-left)
- [`onParticipantJoining(participantJoiningEvent: ParticipantJoiningEvent)`](#on-participant-joining)
- [`onParticipantJoined(participantJoinedEvent: ParticipantJoinedEvent)`](#on-participant-joined)
- [`onParticipantLeft(participantLeftEvent : ParticipantLeftEvent)`](#on-participant-left)
- [`onParticipantCameraVideoAdded(participantCameraVideoAddedEvent: ParticipantCameraVideoAddedEvent)`](#on-participant-camera-video-added)
- [`onParticipantCameraVideoRemoved(participantCameraVideoRemovedEvent: ParticipantCameraVideoRemovedEvent)`](#on-participant-camera-video-removed)
- [`onParticipantScreenShareAdded(participantScreenShareAddedEvent: ParticipantScreenShareAddedEvent)`](#on-participant-screen-share-added)
- [`onParticipantScreenShareRemoved(participantScreenShareRemovedEvent: ParticipantScreenShareRemovedEvent)`](#on-participant-screen-share-removed)
- [`onParticipantMuted(participantMutedEvent: ParticipantMutedEvent)`](#on-participant-muted)
- [`onParticipantUnmuted(participantUnmutedEvent: ParticipantUnmutedEvent)`](#on-participant-unmuted)
- [`onParticipantDeaf(participantDeafEvent: ParticipantDeafEvent)`](#on-participant-deaf)
- [`onParticipantUndeaf(participantUndeafEvent: ParticipantUndeafEvent)`](#on-participant-undeaf)
- [`onParticipantStartedTalking(participantStartedTalkingEvent: ParticipantStartedTalkingEvent)`](#on-participant-started-talking)
- [`onParticipantStoppedTalking(participantStoppedTalkingEvent: ParticipantStoppedTalkingEvent)`](#on-participant-stopped-talking)
\
\
<a name="on-ringing"></a>

## `onRinging(_ callRingingEvent: CallRingingEvent)`

### Description

Method that is triggered when a call is ringing

### Arguments

- `callRingingEvent`: [`CallRingingEvent`](./CallRingingEvent) - Event instance which is used when a call is ringing.
Does not contain any additional data.

### Returns

- `none`
\
\
<a name="on-early-media"></a>

## `onEarlyMedia(_ callEarlyMediaEvent: CallEarlyMediaEvent)`

### Description

Method that is triggered when there is media to be played before establishing a call.

### Arguments

- `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Event instance which is used when there is media
to be played before establishing a call. Does not contain any additional data.

### Returns

- `none`
\
\
<a name="on-established"></a>

## `onEstablished(_ callEstablishedEvent: CallEstablishedEvent)`

### Description

Method that is triggered when a call is established.

### Arguments

- `callEstablishedEvent`: [`CallEstablishedEvent`](./CallEstablishedEvent) - Event instance which contains data relevant to
establishing a call. Contains local and remote RTC video track data.

### Returns

- `none`
\
\
<a name="on-hangup"></a>

## `onHangup(_ callHangupEvent: CallHangupEvent)`

### Description

Method that is triggered when a call has been hung up.
This covers both normal hang up and when a call has been hung up because of an error.

### Arguments

- `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Event instance which contains data relevant to the hangup.
Contains data about the hangup error code, which informs if the call ended without an error or with a certain error (depending on the code).

### Returns

- `none`
\
\
<a name="on-error"></a>

## `onError(error: ErrorEvent)`

### Description

Method that is triggered when a call has encountered an error which does not hang up the call.

### Arguments

- `errorEvent`: [`ErrorEvent`](./ErrorEvent) - Event instance which contains data relevant to the error.
Contains data about the error code.

### Returns

- `none`
\
\
<a name="on-camera-video-added"></a>

## `onCameraVideoAdded(cameraVideoAddedEvent: CameraVideoAddedEvent)`

### Description

Method that is triggered when camera video has been added locally on a call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event instance which contains the local camera RTC video track.

### Returns

- `none`
\
\
<a name="on-camera-video-updated"></a>

## `onCameraVideoUpdated(cameraVideoUpdatedEvent: CameraVideoUpdatedEvent)`

### Description

Method that is triggered when camera video has been updated (in any way changed) locally on a call.

### Arguments

- `cameraVideoUpdatedEvent`: [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent) - Event instance which contains the updated local camera
RTC video track.

### Returns

- `none`
\
\
<a name="on-camera-video-removed"></a>

## `onCameraVideoRemoved()`

### Description

Method that is triggered when camera video has been removed locally on a call.

### Arguments

- `none`

### Returns

- `none`
\
\
<a name="on-screen-share-added"></a>

## `onScreenShareAdded(screenShareAddedEvent: ScreenShareAddedEvent)`

### Description

Method that is triggered when screen sharing has been started locally on a call.

### Arguments

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event instance which contains the local screenshare
RTC video track.

### Returns

- `none`
\
\
<a name="on-screen-share-removed"></a>

## `onScreenShareRemoved()`

### Description

Method that is triggered when screen sharing has been stopped locally on a call.

### Arguments

- `none`

### Returns

- `none`
\
\
<a name="on-conference-joined"></a>

## `onConferenceJoined(conferenceJoinedEvent: ConferenceJoinedEvent)`

### Description

Method that is triggered when the call has been added into a conference.

### Arguments

- `conferenceJoinedEvent`: [`ConferenceJoinedEvent`](./ConferenceJoinedEvent) - Event instance which contains data about the conference
that has been joined. Contains data about the conference id, name, and the participants already inside the conference.

### Returns

- `none`
\
\
<a name="on-conference-left"></a>

## `onConferenceLeft(conferenceLeftEvent: ConferenceLeftEvent)`

### Description

Method that is triggered when the call has been removed from a conference.

### Arguments

- `conferenceLeftEvent`: [`ConferenceLeftEvent`](./ConferenceLeftEvent) - Event instance which contains data about the manner in which
the conference has been left. Contains data about the error code that the conference has been left with, be it no error or other.

### Returns

- `none`
\
\
<a name="on-participant-joining"></a>

## `onParticipantJoining(participantJoiningEvent: ParticipantJoiningEvent)`

### Description

Method that is triggered when another participant is being added to the conference.

### Arguments

- `participantJoiningEvent`: [`ParticipantJoiningEvent`](./ParticipantJoiningEvent) - Event instance which contains data about the participant
that is currently trying to join the conference.

### Returns

- `none`
\
\
<a name="on-participant-joined"></a>

## `onParticipantJoined(participantJoinedEvent: ParticipantJoinedEvent)`

### Description

Method that is triggered when another participant has been added to the conference.

### Arguments

- `participantJoinedEvent`: [`ParticipantJoinedEvent`](./ParticipantJoinedEvent) - Event instance which contains data about the participant
that has joined the conference.

### Returns

- `none`
\
\
<a name="on-participant-left"></a>

## `onParticipantLeft(participantLeftEvent : ParticipantLeftEvent)`

### Description

Method that is triggered when another participant has left the conference.

### Arguments

- `participantLeftEvent`: [`ParticipantLeftEvent`](./ParticipantLeftEvent) - Event instance which contains data about the participant
that has left the conference.

### Returns

- `none`
\
\
<a name="on-participant-camera-video-added"></a>

## `onParticipantCameraVideoAdded(participantCameraVideoAddedEvent: ParticipantCameraVideoAddedEvent)`

### Description

Method that is triggered when another participant has added their camera video to the conference.

### Arguments

- `participantCameraVideoAddedEvent`: [`ParticipantCameraVideoAddedEvent`](./ParticipantCameraVideoAddedEvent) -
Event instance which contains data about the added remote camera video and which specific participant added it.

### Returns

- `none`
\
\
<a name="on-participant-camera-video-removed"></a>

## `onParticipantCameraVideoRemoved(participantCameraVideoRemovedEvent: ParticipantCameraVideoRemovedEvent)`

### Description

Method that is triggered when another participant has removed their camera video from the conference.

### Arguments

- `participantCameraVideoRemovedEvent`: [`ParticipantCameraVideoRemovedEvent`](./ParticipantCameraVideoRemovedEvent) -
Event instance which contains data describing which participant removed their camera video.

### Returns

- `none`
\
\
<a name="on-participant-screen-share-added"></a>

## `onParticipantScreenShareAdded(participantScreenShareAddedEvent: ParticipantScreenShareAddedEvent)`

### Description

Method that is triggered when another participant has shared their screen to the conference.

### Arguments

- `participantScreenShareAddedEvent`: [`ParticipantScreenShareAddedEvent`](./ParticipantScreenShareAddedEvent) -
Event instance which contains data about the added remote screenshare video and which specific participant added it.

### Returns

- `none`
\
\
<a name="on-participant-screen-share-removed"></a>

## `onParticipantScreenShareRemoved(participantScreenShareRemovedEvent: ParticipantScreenShareRemovedEvent)`

### Description

Method that is triggered when another participant has removed their shared screen from the conference.

### Arguments

- `participantScreenShareRemovedEvent`: [`ParticipantScreenShareRemovedEvent`](./ParticipantScreenShareRemovedEvent) -
Event instance which contains data describing which participant removed their screenshare video.

### Returns

- `none`
\
\
<a name="on-participant-muted"></a>

## `onParticipantMuted(participantMutedEvent: ParticipantMutedEvent)`

### Description

Method that is triggered when another participant has been muted in the conference.

### Arguments

- `participantMutedEvent`: [`ParticipantMutedEvent`](./ParticipantMutedEvent) - Event instance which contains data describing which participant
has been muted.

### Returns

- `none`
\
\
<a name="on-participant-unmuted"></a>

## `onParticipantUnmuted(participantUnmutedEvent: ParticipantUnmutedEvent)`

### Description

Method that is triggered when another participant has been unmuted in the conference.

### Arguments

- `participantUnmutedEvent`: [`ParticipantUnmutedEvent`](./ParticipantUnmutedEvent) - Event instance which contains data describing which participant
has been unmuted.

### Returns

- `none`
\
\
<a name="on-participant-deaf"></a>

## `onParticipantDeaf(participantDeafEvent: ParticipantDeafEvent)`

### Description

Method that is triggered when another participant has been deafened in the conference.

### Arguments

- `participantDeafEvent`: [`ParticipantDeafEvent`](./ParticipantDeafEvent) - Event instance which contains data describing which participant
has been deafened.

### Returns

- `none`
\
\
<a name="on-participant-undeaf"></a>

## `onParticipantUndeaf(participantUndeafEvent: ParticipantUndeafEvent)`

### Description

Method that is triggered when another participant has been undeafened in the conference.

### Arguments

- `participantUndeafEvent`: [`ParticipantUndeafEvent`](./ParticipantUndeafEvent) - Event instance which contains data describing which participant
has been undeafened.

### Returns

- `none`
\
\
<a name="on-participant-started-talking"></a>

## `onParticipantStartedTalking(participantStartedTalkingEvent: ParticipantStartedTalkingEvent)`

### Description

Method that is triggered when another participant starts talking in the conference.

### Arguments

- `participantStartedTalkingEvent`: [`ParticipantStartedTalkingEvent`](./ParticipantStartedTalkingEvent) - Event instance which contains data
which participant has started talking.

### Returns

- `none`
\
\
<a name="on-participant-stopped-talking"></a>

## `onParticipantStoppedTalking(participantStoppedTalkingEvent: ParticipantStoppedTalkingEvent)`

### Description

Method that is triggered when another participant stops talking in the conference.

### Arguments

- `participantStoppedTalkingEvent`: [`ParticipantStoppedTalkingEvent`](./ParticipantStoppedTalkingEvent) - Event instance which contains data
which participant has stopped talking.

### Returns

- `none`
