Infobip RTC is an iOS SDK which enables you to take advantage of Infobip platform by giving you the ability to
enrich your iOS applications with real-time communications in minimum time, while you focus on your application's
user experience and business logic. We currently support audio and video calls between two web or app users, and phone
calls between a web or an app user and actual phone device.

We have prepared few tutorials for you to get you started:

- Prerequisites
    - [First-time setup](Setup)
    - [Getting the SDK](Getting-the-SDK)
    - [Authentication](Authentication)
    - [Permissions](Permissions)
    - [Getting-InfobipRTC-Client](Getting-InfobipRTC-Client)
- [Video Distribution](Video-distribution)
- [Integration with Calls API](Integration-with-Calls-API)
- [Network quality events](Network-Quality-Events)
- [Handling call reconnects](Handling-Reconnects)

There is also one-stop [Quick Start Guide](https://github.com/infobip/infobip-rtc-ios) that will give you everything
you need to start building awesome RTC-enabled apps.

Following the major release of our new **RTC SDK 2.0**, we are deprecating the SDK 1.x releases. The SDK 1.x will be
**out of service** on **31/10/2023**. To migrate from RTC SDK 1.x to 2.x, consult our migration guides:

- [Migration-overview](Migration-overview)
- [WebRTC calls](WebRTC-to-WebRTC-calls-migration-guide)
- [Phone calls](WebRTC-to-Phone-calls-migration-guide)

Reference documentation is also available:

- [InfobipRTC](InfobipRTC)
- [Call](Call)
- [IncomingCall](IncomingCall)
- [CallRequest](CallRequest)
- [CallOptions](CallOptions)
- [CallEventListener](CallEventListener)

- [WebrtcCall](WebrtcCall)
- [IncomingWebrtcCall](IncomingWebrtcCall)
- [CallWebrtcRequest](CallWebrtcRequest)
- [WebrtcCallOptions](WebrtcCallOptions)
- [WebrtcCallEventListener](WebrtcCallEventListener)

- [PhoneCall](PhoneCall)
- [CallPhoneRequest](CallPhoneRequest)
- [PhoneCallOptions](PhoneCallOptions)
- [PhoneCallEventListener](PhoneCallEventListener)

- [ViberCall](ViberCall)
- [CallViberRequest](CallViberRequest)
- [ViberCallOptions](ViberCallOptions)
- [ViberCallEventListener](ViberCallEventListener)

- [RoomCall](RoomCall)
- [RoomRequest](RoomRequest)
- [RoomCallOptions](RoomCallOptions)
- [RoomCallEventListener](RoomCallEventListener)

- [ApplicationCall](ApplicationCall)
- [IncomingApplicationCall](IncomingApplicationCall)
- [CallApplicationRequest](CallApplicationRequest)
- [ApplicationCallOptions](ApplicationCallOptions)
- [ApplicationCallEventListener](ApplicationCallEventListener)
- [IncomingApplicationCallEventListener](IncomingApplicationCallEventListener)
- [InfobipCallsConfiguration](InfobipCallsConfiguration)

- [AudioOptions](AudioOptions)
- [AudioQualityMode](AudioQualityMode)
- [VideoOptions](VideoOptions)
- [VideoMode](VideoMode)
- [VideoFilter](./VideoFilter)
- [VideoFilterManager](./VideoFilterManager)
- [VideoFilterError](./VideoFilterError)
- [DeclineOptions](DeclineOptions)
- [CameraOrientation](CameraOrientation)
- [RecordingOptions](RecordingOptions)
- [RecordingType](RecordingType)

- [DataChannel](DataChannel)
- [DataChannelEventListener](DataChannelEventListener)

- [CallRingingEvent](CallRingingEvent)
- [CallEstablishedEvent](CallEstablishedEvent)
- [CallHangupEvent](CallHangupEvent)
- [ErrorEvent](ErrorEvent)

- [CameraVideoAddedEvent](CameraVideoAddedEvent)
- [CameraVideoUpdatedEvent](CameraVideoUpdatedEvent)
- [CameraVideoRemovedEvent](CameraVideoRemovedEvent)
- [ScreenShareAddedEvent](ScreenShareAddedEvent)
- [ScreenShareRemovedEvent](ScreenShareRemovedEvent)
- [ConferenceJoinedEvent](ConferenceJoinedEvent)
- [ConferenceLeftEvent](ConferenceLeftEvent)
- [RoomJoinedEvent](RoomJoinedEvent)
- [RoomLeftEvent](RoomLeftEvent)
- [ParticipantCameraVideoAddedEvent](ParticipantCameraVideoAddedEvent)
- [ParticipantCameraVideoRemovedEvent](ParticipantCameraVideoRemovedEvent)
- [ParticipantScreenShareAddedEvent](ParticipantScreenShareAddedEvent)
- [ParticipantScreenShareRemovedEvent](ParticipantScreenShareRemovedEvent)
- [ParticipantMutedEvent](ParticipantMutedEvent)
- [ParticipantUnmutedEvent](ParticipantUnmutedEvent)
- [ParticipantDeafEvent](ParticipantDeafEvent)
- [ParticipantUndeafEvent](ParticipantUndeafEvent)
- [ParticipantBlindedEvent](ParticipantBlindedEvent)
- [ParticipantUnblindedEvent](ParticipantUnblindedEvent)
- [ParticipantJoiningEvent](ParticipantJoiningEvent)
- [ParticipantJoinedEvent](ParticipantJoinedEvent)
- [ParticipantLeftEvent](ParticipantLeftEvent)
- [ParticipantStartedTalkingEvent](ParticipantStartedTalkingEvent)
- [ParticipantStoppedTalkingEvent](ParticipantStoppedTalkingEvent)
- [ParticipantDisconnectedEvent](ParticipantDisconnectedEvent)
- [ParticipantReconnectedEvent](ParticipantReconnectedEvent)
- [RemoteDisconnectedEvent](RemoteDisconnectedEvent)
- [RemoteReconnectedEvent](RemoteReconnectedEvent)
- [DialogJoinedEvent](DialogJoinedEvent)
- [DialogLeftEvent](DialogLeftEvent)
- [TextDeliveredEvent](TextDeliveredEvent)
- [TextReceivedEvent](TextReceivedEvent)
- [BroadcastTextReceivedEvent](BroadcastTextReceivedEvent)
- [CallRecordingStartedEvent](CallRecordingStartedEvent)
- [CallRecordingStoppedEvent](CallRecordingStoppedEvent)
- [ConferenceRecordingStartedEvent](ConferenceRecordingStartedEvent)
- [ConferenceRecordingStoppedEvent](ConferenceRecordingStoppedEvent)
- [DialogRecordingStartedEvent](DialogRecordingStartedEvent)
- [DialogRecordingStoppedEvent](DialogRecordingStoppedEvent)
- [RoomRecordingStartedEvent](RoomRecordingStartedEvent)
- [RoleChangedEvent](RoleChangedEvent)
- [ParticipantRoleChangedEvent](ParticipantRoleChangedEvent)

- [AudioStats](AudioStats)
- [TotalMediaStats](TotalMediaStats)
- [CurrentMediaStats](CurrentMediaStats)

- [Participant](Participant)
- [ParticipantState](ParticipantState)
- [ParticipantMedia](ParticipantMedia)

- [Endpoint](Endpoint)
- [EndpointType](EndpointType)
- [WebrtcEndpoint](WebrtcEndpoint)
- [PhoneEndpoint](PhoneEndpoint)
- [SipEndpoint](SipEndpoint)
- [WebsocketEndpoint](WebsocketEndpoint)

- [Role](Role)
- [RoleType](RoleType)
- [DefaultRole](DefaultRole)
- [ListenerRole](ListenerRole)
- [MonitorRole](MonitorRole)
- [AdvisorRole](AdvisorRole)
- [AuditorRole](AuditorRole)

- [NetworkQuality](NetworkQuality)
- [NetworkQualityChangedEvent](NetworkQualityChangedEvent)
- [ParticipantNetworkQualityChangedEvent](ParticipantNetworkQualityChangedEvent)
- [RemoteNetworkQualityChangedEvent](RemoteNetworkQualityChangedEvent)
- [NetworkQualityEventListener](NetworkQualityEventListener)
- [ParticipantNetworkQualityEventListener](ParticipantNetworkQualityEventListener)
- [RemoteNetworkQualityEventListener](RemoteNetworkQualityEventListener)

- [CallReconnectingEvent](CallReconnectingEvent)
- [CallReconnectedEvent](CallReconnectedEvent)

- [Audio](Audio)
- [Video](Video)
- [VideoTrack](VideoTrack)
- [VideoRemovalReason](VideoRemovalReason)
- [CallStatus](CallStatus)
- [CallError](CallError)
- [ApplicationCallError](ApplicationCallError)
- [ErrorCode](ErrorCode)
- [InfobipSimulator](InfobipSimulator)
- [RecordingState](RecordingState)

- [AudioDeviceEventListener](AudioDeviceEventListener)
- [ActiveAudioDeviceChangedEvent](ActiveAudioDeviceChangedEvent)
- [AvailableAudioDevicesChangedEvent](AvailableAudioDevicesChangedEvent)
- [AudioDevice](AudioDevice)
- [AudioDeviceManager](AudioDeviceManager)
