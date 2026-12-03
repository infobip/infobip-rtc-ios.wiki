> **Note**
>
> Before you start with the migration, you need to upgrade the **InfobipRTC** dependency to version 2.1.0 or newer.
> We publish it on Swift Package Manager and Carthage. CocoaPods publishing has been discontinued, and version 2.6.14 is
> the last one available there. If you use CocoaPods, you can migrate using 2.6.14, or move to Swift Package Manager or
> Carthage to get newer versions. See [Getting the SDK](Getting-the-SDK).

## [`callPhone(_ callPhoneRequest: CallPhoneRequest, _ phoneCallOptions: PhoneCallOptions) throws -> PhoneCall`](./InfobipRTC#call-phone)

If you previously used the
[`callPhoneNumber`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/InfobipRTC#call-phone-number)
method, start by migrating to the newly added [`callPhone`](./InfobipRTC#call-phone) method. Same as before, this
method is used to establish calls between WebRTC and phone endpoints.

### Arguments

The first argument changed from `CallRequest` to the more specific [`CallPhoneRequest`](./CallPhoneRequest).
Also, the second, optional, argument changed from `CallPhoneNumberOptions` to [`PhoneCallOptions`](./PhoneCallOptions).

### Returns

The return type has changed to [`PhoneCall`](./PhoneCall), and should be used instead of the previously available
[`OutgoingCall`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/OutgoingCall).
Consult the documentation of the [`PhoneCall`](./PhoneCall) to get familiar with the newly added methods that can be
used with it.

### Example

- Initiate a phone call in SDK 1.x

```swift
let token = obtainToken()
let infobipRTC = getInfobipRTCInstance()

let callRequest = CallRequest(token, destination: "41793026727", callDelegate: self)
let callPhoneNumberOptions = CallPhoneNumberOptions(from: "33712345678")
let call = infobipRTC.callPhoneNumber(callRequest, callPhoneNumberOptions)
```

- Initiate a phone call in SDK 2.0

```swift 
let token = obtainToken()
let infobipRTC = getInfobipRTCInstance()

let callPhoneRequest = CallPhoneRequest(token, destination: "41793026727", phoneCallEventListener: self)
let phoneCallOptions = PhoneCallOptions(from: "33712345678")
let call = infobipRTC.callPhone(callPhoneRequest, phoneCallOptions)
```

## [`PhoneCall`](./PhoneCall)

Deprecated [`Call`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call) and newly added
[`PhoneCall`](./PhoneCall) support a similar set of methods, but there are some notable changes:

* [`options`](./PhoneCall#options) method now returns the [`PhoneCallOptions`](./PhoneCallOptions) instead of the
  previous [`CallPhoneNumberOptions`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/CallPhoneNumberOptions)
* if you previously configured
  [`RecordingOptions`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/RecordingOptions) on your
  individual calls, please note that this yet not supported when migrating to RTC SDK 2.0 (for more details,
  consult [Recording](#recording) section of the migration guide)
* [`source`](./Call#source) and [`destination`](./Call#destination) methods now return the [`Endpoint`](./Endpoint)
  object instead of previous [`RTCUser`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/RTCUser)
* [`delegate`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#delegate) field was renamed to
  [`phoneCallEventListener`](./PhoneCall#phone-call-event-listener) and it configures
  [`PhoneCallEventListener`](./PhoneCallEventListener) instead of previous
  [`CallDelegate`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/CallDelegate).
* A new [`counterpart`](./Call#counterpart) method has been introduced to make accessing the remote endpoint easier in
  your own application. It returns an [`Endpoint`](./Endpoint) object.
* [`correlationId`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#correlation-id) method has
  been removed from the new [`PhoneCall`](./PhoneCall)
* [`recordingOptions`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/Call#recording-options) method has
  been removed from the new [`PhoneCall`](./PhoneCall)

## [`PhoneCallEventListener`](./PhoneCallEventListener)

There are several breaking changes concerning the configuration of the event handlers that respond to the received
events.
Breaking changes in context to events are caused either by an event or it's payload being changed, or a new event being
introduced.

### [`CallRingingEvent`](./CallRingingEvent)

There are no changes to the payload of the `CallRingingEvent`

### [`CallEarlyMediaEvent`](./CallEarlyMediaEvent)

There are no changes to the payload of the `CallEarlyMediaEvent`

### [`CallEstablishedEvent`](./CallEstablishedEvent)

Event though the local and remote video media that was previously passed through `CallEstablishedEvent` was never used
in the context of phone calls, it is important to note that this event's payload is now empty.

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

<a name="recording"></a>

## Recording

If you already have [Recording add-on](https://www.infobip.com/docs/voice-and-video/add-ons#recording) enabled on account
level, you can set the recording preferences under `Channels & Numbers > WebRTC > Recording` or control it via `ALWAYS`,
`ON_DEMAND` and `DISABLED` recording flag when [generating the token](https://www.infobip.com/docs/api#programmable-communications/webrtc/generate-webrtc-token)
for the session.

When `ON_DEMAND` flag is used, [`RecordingOptions`](./RecordingOptions) should be passed via
[`PhoneCallOptions`](./PhoneCallOptions). Note that [`RecordingOptions`](./RecordingOptions) are different from the previously
available [`RecordingOptions`](https://github.com/infobip/infobip-rtc-ios-1.x-deprecated/wiki/RecordingOptions) (1.x).

To determine the expected behaviour when combining any of these three elements, consult the
[`Outcome of the recording`](https://www.infobip.com/docs/voice-and-video/webrtc#recordwebrtc-calls-features) table.

To access recording files, use the available [`API`](https://www.infobip.com/docs/api/channels/voice/calls/files-and-recordings/get-dialogs-recordings)
or [`Portal`](https://portal.infobip.com/apps/voice/recording/dialogs), passing [`call identifier`](./Call#id) as the `callId` parameter.

