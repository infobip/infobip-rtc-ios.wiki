> **Note**
>
> Before you start with the migration, you need to upgrade the **InfobipRTC** dependency to version 2.1.0 or newer.
> We publish it on Swift Package Manager and Carthage. CocoaPods publishing has been discontinued, and version 2.6.14 is
> the last one available there. If you use CocoaPods, you can migrate using 2.6.14, or move to Swift Package Manager or
> Carthage to get newer versions. See [Getting the SDK](Getting-the-SDK).

## [`callWebrtc(_ callWebrtcRequest: CallWebrtcRequest, _ webrtcCallOptions: WebrtcCallOptions) throws -> WebrtcCall`](./InfobipRTC#call-webrtc-with-options)

If you previously used the [`call`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/InfobipRTC#call)
method, start by migrating to the newly added [`callWebrtc`](./InfobipRTC#call-webrtc) method.
Same as before, this method is used to establish calls between two WebRTC endpoints.

### Arguments

The first argument changed from `CallRequest` to the more specific [`CallWebrtcRequest`](./CallWebrtcRequest).
Also, the second, optional, argument changed from `CallOptions` to [`WebrtcCallOptions`](./WebrtcCallOptions).

### Returns

The return type has changed to [`WebrtcCall`](./WebrtcCall) and should be used instead of the previously available
[`OutgoingCall`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/OutgoingCall).
Consult the documentation of the [`WebrtcCall`](./WebrtcCall) to get familiar with the newly added methods that can be
used with it.

### Example

- Initiate a WebRTC call with video in SDK 1.x

```swift
let token = obtainToken()
let infobipRTC = getInfobipRTCInstance()

let callRequest = CallRequest(token, destination: "Alice", callDelegate: self)
let callOptions = CallOptions(video: true)
let call = infobipRTC.call(callRequest, callOptions)
```

- Initiate a WebRTC call with video in SDK 2.0

```swift 
let token = obtainToken()
let infobipRTC = getInfobipRTCInstance()

let callWebrtcRequest = CallWebrtcRequest(token, destination: "Alice", webrtcCallEventListener: self)
let webrtcCallOptions = WebrtcCallOptions(video: true)
let webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest, webrtcCallOptions)
```

## [`WebrtcCall`](./WebrtcCall)

Deprecated [`Call`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call) and newly added
[`WebrtcCall`](./WebrtcCall) support a similar set of methods, but there are some notable changes:

* [`options`](./WebrtcCall#options) method now returns the [`WebrtcCallOptions`](./WebrtcCallOptions) instead of the
  previous [`CallOptions`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/CallOptions)
* if you previously configured
  [`RecordingOptions`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/RecordingOptions) on your
  individual calls, please note that this yet not supported when migrating to RTC SDK 2.0 (for more details,
  consult [Recording](#recording) section of the migration guide)
* [`source`](./Call#source) and [`destination`](./Call#destination) methods now return the [`Endpoint`](./Endpoint)
  object instead of previous [`RTCUser`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/RTCUser)
* [`localVideo`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#local-video) method was renamed
  to [`cameraVideo`](./WebrtcCall#camera-video), which lets you turn Your camera on or off.
* [`hasLocalVideo`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#has-local-video) and
  [`hasRemoteVideo`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#has-remote-video) methods have
  been renamed to [`hasCameraVideo`](./WebrtcCall#has-camera-video)
  and [`hasRemoteCameraVideo`](./WebrtcCall#has-remote-camera-video).
  Also, [`hasRemoteScreenShare`](./WebrtcCall#has-remote-screen-share) method has been added to differentiate between
  remote camera video and remote screen share, as the old `hasRemoteVideo` method returned `true` for any remote video
  track, whether it was camera or screen share.
* [`localVideoTrack`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#local-video-track) method was
  split in two methods: [`localCameraTrack`](./WebrtcCall#local-camera-track)
  and [`localScreenShareTrack`](./WebrtcCall#local-screen-share-track), which return local camera video track, and local
  screen share track, respectfully.
* [`remoteVideoTrack`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#remote-video-track) method
  was split in two methods: [`remoteCameraTrack`](./WebrtcCall#remote-camera-track)
  and [`remoteScreenShareTrack`](./WebrtcCall#remote-screen-share-track), which return remote camera video track, and
  remote screen share track, respectfully.
* [`delegate`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#delegate) field was renamed to
  [`webrtcCallEventListener`](./WebrtcCall#webrtc-call-event-listener) and it configures
  [`WebrtcCallEventListener`](./WebrtcCallEventListener) instead of previous
  [`CallDelegate`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/CallDelegate).
* A new [`customData`](./WebrtcCall#custom-data) method has been introduced. It gives you access to custom data you send
  when making a WebRTC call. This method returns `CustomData` defined as an object with key-value string pairs.
* A new [`counterpart`](./Call#counterpart) method has been introduced to make accessing the remote endpoint easier in
  your own application. It returns an [`Endpoint`](./Endpoint) object.
* [`correlationId`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#correlation-id) method has
  been removed from the new [`WebrtcCall`](./WebrtcCall)
* [`recordingOptions`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#recording-options) method has
  been removed from the new [`WebrtcCall`](./WebrtcCall)

## [`WebrtcCallEventListener`](./WebrtcCallEventListener)

There are several breaking changes concerning the configuration of the event handlers that respond to the received
events.
Breaking changes in context to events are caused either by an event or it's payload being changed, or a new event being
introduced.

### [`CallRingingEvent`](./CallRingingEvent)

There are no changes to the payload of the `CallRingingEvent`

### [`CallEarlyMediaEvent`](./CallEarlyMediaEvent)

There are no changes to the payload of the `CallEarlyMediaEvent`

### [`CallEstablishedEvent`](./CallEstablishedEvent)

The payload of the `CallEstablishedEvent` has changed.
While local and remote video media was passed before, this event's payload is now empty, as the aforementioned payload
is now passed through video-related events that we will mention later in this guide.

### [`CallHangupEvent`](./CallHangupEvent)

There are no changes to the payload of the `CallHangupEvent`

### [`ErrorEvent`](./ErrorEvent)

`ErrorEvent` was introduced instead of the previous
[`CallErrorEvent`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/CallErrorEvent), and you should now
use `errorCode` instead of the previous `reason` property. Note that the type of these fields stayed the same, they both
provide you with an appropriate [`ErrorCode`](./ErrorCode).

When using SDK 2.0, you may encounter
[`Calls API error codes`](https://www.infobip.com/docs/essentials/response-status-and-error-codes#calls-api-error-codes)
and [`WebRTC error codes`](https://www.infobip.com/docs/essentials/response-status-and-error-codes#webrtc-error-codes).

Note that [`ErrorEvent`](./ErrorEvent) event is now emitted only when a call encounters an error which **does not**
hang up the call, unlike the case with receiving error events before.

### Local and remote video events

In the SDK versions 1.x, when either side in a call turned their camera video or screen share on or off,
a [`CallUpdatedEvent`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/CallUpdatedEvent) event was
emitted.

With the SDK 2.0 release, a set of new events should be handled for these scenarios:

* For local video and screen share handling, you will receive the following events which you need to handle:
    * [`CameraVideoAddedEvent`](./CameraVideoAddedEvent)
    * [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent)
    * [`ScreenShareAddedEvent`](./ScreenShareAddedEvent)

> When you remove local camera or screen share video, their respective handler will be triggered:
>  * `onCameraVideoRemoved` for removing local camera video.
>  * `onScreenShareRemoved` for removing local screen share.

* For remote video and screen share handling, you will receive the following events which you need to handle:
    * [`CameraVideoAddedEvent`](./CameraVideoAddedEvent)
    * [`ScreenShareAddedEvent`](./ScreenShareAddedEvent)

> When you remove local camera or screen share video, their respective handler will be triggered:
>  * `onRemoteCameraVideoRemoved` for removing remote camera video.
>  * `onRemoteScreenShareRemoved` for removing remote screen share.

Consult the above listed links for documentation to get familiar with events and their payloads.

> **Note**
> All the events should be registered with their respective handlers in Your implementation of `WebrtcCallEventListener`

### Remote audio event handling

Among new event handling methods, there are also two new methods to handle remote audio changes:

* `onRemoteMuted` method is triggered when a remote endpoint becomes muted in a WebRTC call.
* `onRemoteUnmuted` method is triggered when a remote endpoint becomes unmuted in a WebRTC call.

## Receiving a WebRTC call

In the SDK versions 1.x, you would handle incoming call by providing
the [`handleIncomingCall`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/InfobipRTC#handle-incoming-call)
method with received [`payload`](https://developer.apple.com/documentation/pushkit/pkpushpayload) (or the same payload
represented as dictionary) and getting the instance of
[`IncomingCall`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/IncomingCall) object in return.

With the SDK 2.0 release, the [`handleIncomingCall`](./InfobipRTC#handle-incoming-call) method is
expecting the [`IncomingCallEventListener`](./IncomingCallEventListener) as the second parameter to be provided besides
the [`payload`](https://developer.apple.com/documentation/pushkit/pkpushpayload).

* For handling incoming WebRTC call, you will receive the following event which you need to handle:
    * [`IncomingWebrtcCallEvent`](./IncomingWebrtcCallEvent)

Consult the above listed links for documentation to get familiar with events and their payloads.

- Receiving a WebRTC call in SDK 1.x

```swift
let infobipRTC = getInfobipRTCInstance()
func pushRegistry(_ registry: PKPushRegistry, didReceiveIncomingPushWith payload: PKPushPayload, for type: PKPushType) {
    if type == .voIP {
        os_log("Received VoIP Push Notification %@", payload.dictionaryPayload)
        if infobipRTC.isIncomingCall(payload) {
          if let incomingCall = infobipRTC.handleIncomingCall(payload) {
              incomingCall.accept() // or incomingCall.decline()
          }
       }   
    }
}
```

- Receiving a WebRTC call in SDK 2.0

```swift
let infobipRTC = getInfobipRTCInstance()
func pushRegistry(_ registry: PKPushRegistry, didReceiveIncomingPushWith payload: PKPushPayload, for type: PKPushType) {
    if type == .voIP {
        os_log("Received VoIP Push Notification %@", payload.dictionaryPayload)
        if infobipRTC.isIncomingCall(payload) {
            infobipRTC.handleIncomingCall(payload, incomingCallEventListener: self)
        }
    }
}

func onIncomingWebrtcCall(incomingWebrtcCallEvent: IncomingWebrtcCallEvent) {
    let incomingWebrtcCall = incomingWebrtcCallEvent.incomingWebrtcCall
    incomingWebrtcCall.accept() // or incomingWebrtcCall.decline()
}
```

<a name="recording"></a>

## Recording

If you already have [Recording add-on](https://www.infobip.com/docs/voice-and-video/add-ons#recording) enabled on account
level, you can set the recording preferences under `Channels & Numbers > WebRTC > Recording` or control it via `ALWAYS`,
`ON_DEMAND` and `DISABLED` recording flag when [generating the token](https://www.infobip.com/docs/api#programmable-communications/webrtc/generate-webrtc-token)
for the session.

When `ON_DEMAND` flag is used, [`RecordingOptions`](./RecordingOptions) should be passed via
[`WebrtcCallOptions`](./WebrtcCallOptions). Note that [`RecordingOptions`](./RecordingOptions) are different from the previously
available [`RecordingOptions`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/RecordingOptions) (1.x).

To determine the expected behaviour when combining any of these three elements, consult the
[`Outcome of the recording`](https://www.infobip.com/docs/voice-and-video/webrtc#recordwebrtc-calls-features) table.

To access recording files, use the available [`API`](https://www.infobip.com/docs/api/channels/voice/calls/files-and-recordings/get-dialogs-recordings)
or [`Portal`](https://portal.infobip.com/apps/voice/recording/dialogs), passing [`call identifier`](./Call#id) as the `callId` parameter.
