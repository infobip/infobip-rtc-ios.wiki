- [`onRinging(_ callRingingEvent: CallRingingEvent)`](#on-ringing)
- [`onEarlyMedia(_ callEarlyMediaEvent: CallEarlyMediaEvent)`](#on-early-media)
- [`onEstablished(_ callEstablishedEvent: CallEstablishedEvent)`](#on-established)
- [`onHangup(_ callHangupEvent: CallHangupEvent)`](#on-hangup)
- [`onError(_ errorEvent: ErrorEvent)`](#on-error)
- [`onCameraVideoAdded(_ cameraVideoAddedEvent: CameraVideoAddedEvent)`](#on-camera-video-added)
- [`onCameraVideoUpdated(_ cameraVideoUpdatedEvent: CameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`onCameraVideoRemoved(_ cameraVideoRemovedEvent: CameraVideoRemovedEvent)`](#on-camera-video-removed)
- [`onScreenShareAdded(_ screenShareAddedEvent: ScreenShareAddedEvent)`](#on-screen-share-added)
- [`onScreenShareRemoved(_ screenShareRemovedEvent: ScreenShareRemovedEvent)`](#on-screen-share-removed)
- [`onConferenceJoined(_ conferenceJoinedEvent: ConferenceJoinedEvent)`](#on-conference-joined)
- [`onConferenceLeft(_ conferenceLeftEvent: ConferenceLeftEvent)`](#on-conference-left)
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
- [`onDialogJoined(_ dialogJoinedEvent: DialogJoinedEvent)`](#on-dialog-joined)
- [`onDialogLeft(_ dialogLeftEvent: DialogLeftEvent)`](#on-dialog-left)
- [`onReconnecting(_ callReconnectingEvent: CallReconnectingEvent)`](#on-reconnecting)
- [`onReconnected(_ callReconnectedEvent: CallReconnectedEvent)`](#on-reconnected)
- [`onCallRecordingStarted(_ callRecordingStartedEvent: CallRecordingStartedEvent)`](#on-call-recording-started)
- [`onCallRecordingStopped(_ callRecordingStoppedEvent: CallRecordingStoppedEvent)`](#on-call-recording-stopped)
- [`onConferneceRecordingStarted(_ conferenceRecordingStartedEvent: ConferenceRecordingStartedEvent)`](#on-conference-recording-started)
- [`onConferenceRecordingStopped(_ conferenceRecordingStoppedEvent: ConferenceRecordingStoppedEvent)`](#on-conference-recording-stopped)
- [`onDialogRecordingStarted(_ dialogRecordingStartedEvent: DialogRecordingStartedEvent)`](#on-dialog-recording-started)
- [`onDialogRecordingStopped(_ dialogRecordingStoppedEvent: DialogRecordingStoppedEvent)`](#on-dialog-recording-stopped)
- [`onRoleChanged(_ roleChangedEvent: RoleChangedEvent)`](#on-role-changed)
- [`onParticipantRoleChanged(_ participantRoleChangedEvent: ParticipantRoleChangedEvent)`](#on-participant-role-changed)
- [`onStartedTalking(_ startedTalkingEvent: StartedTalkingEvent)`](#on-started-talking)
- [`onStoppedTalking(_ stoppedTalkingEvent: StoppedTalkingEvent)`](#on-stopped-talking)
- [`onTalkingWhileMuted(_ talkingWhileMutedEvent: TalkingWhileMutedEvent)`](#on-talking-while-muted)
- [`onMessageReceived(_ messageReceivedEvent: MessageReceivedEvent)`](#on-message-received)
- [`onMachineDetectionFinished(_ machineDetectionFinishedEvent: MachineDetectionFinishedEvent)`](#on-machine-detection-finished)
- [`onMachineDetectionFailed(_ machineDetectionFailedEvent: MachineDetectionFailedEvent)`](#on-machine-detection-failed)

\
\
<a name="on-ringing"></a>

## `onRinging(callRingingEvent)`

### Description

Method that is triggered when a call is ringing

### Arguments

- `callRingingEvent`: [`CallRingingEvent`](./CallRingingEvent) - Event instance which is used when a call is ringing.
Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-early-media"></a>

## `onEarlyMedia(callEarlyMediaEvent)`

### Description

Method that is triggered when there is media to be played before establishing a call.

### Arguments

- `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Event instance which is used when there is media
to be played before establishing a call. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-established"></a>

## `onEstablished(callEstablishedEvent)`

### Description

Method that is triggered when a call is established.

### Arguments

- `callEstablishedEvent`: [`CallEstablishedEvent`](./CallEstablishedEvent) - Event instance which is used when a call is 
   established. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-hangup"></a>

## `onHangup(callHangupEvent)`

### Description

Method that is triggered when a call has been hung up.
This covers both normal hang up and when a call has been hung up because of an error.

### Arguments

- `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Event instance which contains data relevant to the hangup.
Contains data about the hangup error code, which informs if the call ended without an error or with a certain error (depending on the code).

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
<a name="on-conference-joined"></a>

## `onConferenceJoined(conferenceJoinedEvent)`

### Description

Method that is triggered when the call has been added into a conference.

### Arguments

- `conferenceJoinedEvent`: [`ConferenceJoinedEvent`](./ConferenceJoinedEvent) - Event instance which contains data about the conference
that has been joined. Contains data about the conference id, name, and the participants already inside the conference.

### Returns

- `N/A`

\
\
<a name="on-conference-left"></a>

## `onConferenceLeft(conferenceLeftEvent)`

### Description

Method that is triggered when the call has been removed from a conference.

### Arguments

- `conferenceLeftEvent`: [`ConferenceLeftEvent`](./ConferenceLeftEvent) - Event instance which contains data about the manner in which
the conference has been left. Contains data about the error code that the conference has been left with, be it no error or other.

### Returns

- `N/A`

\
\
<a name="on-participant-joining"></a>

## `onParticipantJoining(participantJoiningEvent)`

### Description

Method that is triggered when another participant is being added to the conference.

### Arguments

- `participantJoiningEvent`: [`ParticipantJoiningEvent`](./ParticipantJoiningEvent) - Event instance which contains data about the participant
that is currently trying to join the conference.

### Returns

- `N/A`

\
\
<a name="on-participant-joined"></a>

## `onParticipantJoined(participantJoinedEvent)`

### Description

Method that is triggered when another participant has been added to the conference.

### Arguments

- `participantJoinedEvent`: [`ParticipantJoinedEvent`](./ParticipantJoinedEvent) - Event instance which contains data about the participant
that has joined the conference.

### Returns

- `N/A`

\
\
<a name="on-participant-left"></a>

## `onParticipantLeft(participantLeftEvent)`

### Description

Method that is triggered when another participant has left the conference.

### Arguments

- `participantLeftEvent`: [`ParticipantLeftEvent`](./ParticipantLeftEvent) - Event instance which contains data about the participant
that has left the conference.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-added"></a>

## `onParticipantCameraVideoAdded(participantCameraVideoAddedEvent)`

### Description

Method that is triggered when another participant has added their camera video to the conference.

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

Method that is triggered when another participant has removed their camera video from the conference.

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

Method that is triggered when another participant has shared their screen to the conference.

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

Method that is triggered when another participant has removed their shared screen from the conference.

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

Method that is triggered when another participant has been muted in the conference.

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

Method that is triggered when another participant has been unmuted in the conference.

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

Method that is triggered when another participant has been deafened in the conference.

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

Method that is triggered when another participant has been undeafened in the conference.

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

Method that is triggered when another participant has been blinded in the conference.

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

Method that is triggered when another participant has been unblinded in the conference.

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

Method that is triggered when another participant starts talking in the conference.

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

Method that is triggered when another participant stops talking in the conference.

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

Method that is triggered when another participant disconnects.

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

Method that is triggered when another participant reconnects.

### Arguments

- `participantReconnectedEvent`: [`ParticipantReconnectedEvent`](./ParticipantReconnectedEvent) - Event instance which contains data about
  the participant who reconnected.

### Returns

- `N/A`

\
\
<a name="on-dialog-joined"></a>

## `onDialogJoined(dialogJoinedEvent)`

### Description

Method that is triggered when the call joins a dialog.

### Arguments

- `dialogJoinedEvent`: [`DialogJoinedEvent`](./DialogJoinedEvent) - Event instance which contains data about the joined dialog, including the dialog id and the remote participant.

### Returns

- `N/A`

\
\
<a name="on-dialog-left"></a>

## `onDialogLeft(dialogLeftEvent)`

### Description

Method that is triggered when the call leaves the dialog.

### Arguments

- `dialogLeftEvent`: [`DialogLeftEvent`](./DialogLeftEvent) - Event instance which contains data about the manner in which
  the dialog has been left, including the error code that the dialog has been left with, be it no error or other.

### Returns

- `N/A`

\
\
<a name="on-reconnecting"></a>

## `onReconnecting(callReconnectingEvent)`

### Description

Method that is triggered when the call initiates reconnecting process.

### Arguments

- `callReconnectingEvent`: [`CallReconnectingEvent`](./CallReconnectingEvent) - Event instance which is used when the
  call initiates the reconnecting process. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-reconnected"></a>

## `onReconnected(callReconnectedEvent)`

### Description

Method that is triggered when the call has been successfully reconnected.

### Arguments

- `callReconnectedEvent`: [`CallReconnectedEvent`](./CallReconnectedEvent) - Event instance which is used when the
  call has been reconnected. Does not contain any additional data.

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

\
\
<a name="on-call-recording-stopped"></a>

## `onCallRecordingStopped(callRecordingStoppedEvent)`

### Description

Method that is triggered when the call recording has been stopped.

### Arguments

- `callRecordingStoppedEvent`: [`CallRecordingStoppedEvent`](./CallRecordingStoppedEvent) - Event instance which is used when a call
  recording has been stopped. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-conference-recording-started"></a>

## `onConferenceRecordingStarted(conferenceRecordingStartedEvent)`

### Description

Method that is triggered when the conference recording has been started.

### Arguments

- `conferenceRecordingStartedEvent`: [`ConferenceRecordingStartedEvent`](./ConferenceRecordingStartedEvent) - Event instance which contains data about the current
  recording type in the conference when the conference recording is started.

### Returns

- `N/A`

\
\
<a name="on-conference-recording-stopped"></a>

## `onConferenceRecordingStopped(conferenceRecordingStoppedEvent)`

### Description

Method that is triggered when the conference recording has been stopped.

### Arguments

- `conferenceRecordingStoppedEvent`: [`ConferenceRecordingStoppedEvent`](./ConferenceRecordingStoppedEvent) - Event instance which is used when a conference
  recording has been stopped. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-dialog-recording-started"></a>

## `onDialogRecordingStarted(dialogRecordingStartedEvent)`

### Description

Method that is triggered when the dialog recording has been started.

### Arguments

- `dialogRecordingStartedEvent`: [`DialogRecordingStartedEvent`](./DialogRecordingStartedEvent) - Event instance which contains data about the current
  recording type in the dialog when the dialog recording is started.

### Returns

- `N/A`

\
\
<a name="on-dialog-recording-stopped"></a>

## `onDialogRecordingStopped(dialogRecordingStoppedEvent)`

### Description

Method that is triggered when the dialog recording has been stopped.

### Arguments

- `dialogRecordingStoppedEvent`: [`DialogRecordingStoppedEvent`](./DialogRecordingStoppedEvent) - Event instance which is used when a dialog
  recording has been stopped. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-role-changed"></a>

## `onRoleChanged(roleChangedEvent)`

### Description

Method that is triggered when the role of local participant has been changed.

### Arguments

- `roleChangedEvent`: [`RoleChangedEvent`](./RoleChangedEvent) - Event instance which contains data about the new role 
  assigned to the local participant.

### Returns

- `N/A`

\
\
<a name="on-participant-role-changed"></a>

## `onParticipantRoleChanged(participantRoleChangedEvent)`

### Description

Method that is triggered when another participant's role has been changed.

### Arguments

- `participantRoleChangedEvent`: [`ParticipantRoleChangedEvent`](./ParticipantRoleChangedEvent) - Event instance which 
  contains data about the participant whose role has changed.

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

\
\
<a name="on-message-received"></a>

## `onMessageReceived(messageReceivedEvent)`

### Description

Method triggered when a message has been received. A message can be sent to a specific application call by invoking
the [Calls API endpoint](https://www.infobip.com/docs/api/channels/voice/calls/call-legs/call-send-message). Alternatively, messages can be sent to all WebRTC
participants in a conference or dialog by using the Calls API methods for sending a message to
a [conference](https://www.infobip.com/docs/api/channels/voice/calls/conference-calls/conference-send-message) or
a [dialog](https://www.infobip.com/docs/api/channels/voice/calls/dialog-calls/dialog-send-message).

### Arguments

- `messageReceivedEvent`: [`MessageReceivedEvent`](./MessageReceivedEvent) - Event instance containing additional information about the received message.

### Returns

- `N/A`

\
\
<a name="on-machine-detection-finished"></a>

## `onMachineDetectionFinished(machineDetectionFinishedEvent)`

### Description

Method that is triggered
when [Automated Machine Detection (AMD)](https://www.infobip.com/docs/voice-and-video/calls#automated-machine-detection-understanding-calls-api)
has finished successfully. This event provides the detection result indicating whether a human or a machine answered the
call and a map of confidence scores for each detection class.

### Arguments

- `machineDetectionFinishedEvent`: [`MachineDetectionFinishedEvent`](./MachineDetectionFinishedEvent) - Event instance
  which contains the detection result and confidence ratings.

### Returns

- `N/A`

### Example

```swift
func onMachineDetectionFinished(_ machineDetectionFinishedEvent: MachineDetectionFinishedEvent) {
    os_log("Machine detection finished with result: %@", machineDetectionFinishedEvent.detectionResult)
}
```

\
\
<a name="on-machine-detection-failed"></a>

## `onMachineDetectionFailed(machineDetectionFailedEvent)`

### Description

Method that is triggered
when [Automated Machine Detection (AMD)](https://www.infobip.com/docs/voice-and-video/calls#automated-machine-detection-understanding-calls-api)
has failed containing the reason for the failure.

### Arguments

- `machineDetectionFailedEvent`: [`MachineDetectionFailedEvent`](./MachineDetectionFailedEvent) - Event instance which
  contains the reason for the failure.

### Returns

- `N/A`

### Example

```swift
func onMachineDetectionFailed(_ machineDetectionFailedEvent: MachineDetectionFailedEvent) {
    os_log("Machine detection failed: %@", machineDetectionFailedEvent.reason)
}
```