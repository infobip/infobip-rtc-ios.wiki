- [`status: CallStatus`](#status)
- [`networkQualityEventListener: NetworkQualityEventListener?`](#network-quality-event-listener)
- [`audioDeviceManager: AudioDeviceManager`](#audio-device-manager)
- [`id() -> String`](#id)
- [`duration() -> Int`](#duration)
- [`startTime() -> Date?`](#start-time)
- [`establishTime() -> Date?`](#establish-time)
- [`endTime() -> Date?`](#end-time)
- [`source() -> Endpoint`](#source)
- [`destination() -> Endpoint`](#destination)
- [`counterpart() -> Endpoint`](#counterpart)
- [`mute(_ shouldMute: Bool)`](#mute)
- [`muted() -> Bool`](#muted)
- [`speakerphone(_ speakerphone: Bool, _ completionHandler: @escaping (Error?) -> Void)`](#speakerphone)
- [`speakerphone() -> Bool`](#is-speakerphone)
- [`sendDTMF(_ dtmf: String) throws -> Void`](#send-dtmf)
- [`lowDataMode(_ enabled: Bool) -> Void`](#low-data-mode)
- [`hangup()`](#hangup)

\
\
<a name="status"></a>

## `status`

### Description

Read-only property representing the [status](./CallStatus) of the call.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
os_log("Call status: %s", call.status)
```

\
\
<a name="network-quality-event-listener"></a>
## `networkQualityEventListener`

### Description
Configures event handler for network quality events.

### Example
```swift
let call = InfobipRTC.getActiveCall()
call.networkQualityEventListener = self
```

\
\
<a name="audio-device-manager"></a>

## `audioDeviceManager`

### Description

Read-only property representing the [audio device manager](./AudioDeviceManager) which is responsible for
handling audio devices during the call.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
let audioDeviceManager = call.audioDeviceManager
```

\
\
<a name="id"></a>

## `id()`

### Description

Returns a unique call identifier on Infobip RTC platform.

### Arguments

- `none`

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Call ID.

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let call = infobipRTC.callWebrtc(CallWebrtcRequest(token, "Alice", self))
os_log("Call ID: %s", call.id())
```

\
\
<a name="duration"></a>

## `duration()`

### Description

Returns call duration in seconds calculated from the time call was established. `0` if the call has not been established yet.

### Arguments

- `none`

### Returns

- [`Int`](https://developer.apple.com/documentation/swift/int) - Call duration in seconds

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let call = infobipRTC.callWebrtc(CallWebrtcRequest(token, "Alice", self))
...
func onHangup(_ callHangupEvent: CallHangupEvent) {
  os_log("Call duration: %d", call.duration())
}
```

\
\
<a name="start-time"></a>

## `startTime()`

### Description

Returns time when the call started (but has not been established yet). 

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call has been initiated

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
os_log("Start time: %@", call.startTime())
```

\
\
<a name="establish-time"></a>

## `establishTime()`

### Description

Returns time when the call was established. `nil` if the call has not been established yet.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call has been
  established ([`CallEstablishedEvent`](./CallEstablishedEvent) was fired).

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let callWebrtcRequest = CallWebrtcRequest(token, destination: "Alice", webrtcCallEventListener: self)
let call = infobipRTC.callWebrtc(callWebrtcRequest)
...
func onEstablished(_ callEstablishedEvent: CallEstablishedEvent) {
  os_log("Establish time: %@", call.establishTime())
}
```

\
\
<a name="end-time"></a>

## `endTime()`

### Description

Returns time when the call finished. `nil` if the call has not finished yet.

### Arguments

- `none`

### Returns

- [`Date?`](https://developer.apple.com/documentation/foundation/date) - Time when the call has finished 
([`CallHangupEvent`](./CallHangupEvent) was fired)

### Example

```swift
let token = obtainToken()
let infobipRTC: InfobipRTC = getInfobipRTCInstance()

let callWebrtcRequest = CallWebrtcRequest(token, destination: "Alice", webrtcCallEventListener: self)
let call = infobipRTC.callWebrtc(callWebrtcRequest)
...
func onHangup(_ callHangupEvent: CallHangupEvent) {
  os_log("Call finished at: %@", call.endTime())
}
```

\
\
<a name="source"></a>

## `source()`

### Description

Returns the endpoint from which the call originated.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - Endpoint which initiated the call.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
let source = call.source()
```

\
\
<a name="destination"></a>

## `destination()`

### Description

Returns the endpoint which received the call.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - Endpoint which received the call.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
let destination = call.destination()
```

\
\
<a name="counterpart"></a>

## `counterpart()`

### Description

Returns the remote endpoint which is participating in the call.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - Remote endpoint which is participating in the call.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
let counterpart = call.counterpart()
```

\
\
<a name="mute"></a>

## `mute(_ shouldMute)`

### Description

Controls whether the user's audio in the call should be muted after this action. Disabled by default.

### Arguments

- `shouldMute`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio should be muted,
  otherwise `false`.

### Returns

- `none`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
call.mute(true)
```

\
\
<a name="muted"></a>

## `muted()`

### Description

Returns information whether the user's audio in the call is muted.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio is muted, otherwise `false`.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
// toggle audio depending on the current state
call.mute(!call.muted())
```

\
\
<a name="speakerphone"></a>

## `speakerphone(_ speakerphone, _ completionHandler)`

### Description

Controls whether the audio should be played on the speakerphone. Disabled by default.

### Arguments

- `speakerphone`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the audio should be played
  on speakerphone, otherwise `false`.
- `completionHandler`: `(Error?) -> Void` - Completion handler receiving error if setting speakerphone fails

### Returns

- `none`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
call.speakerphone(true) { error in
    if let error = error {
        print("An error has occurred: \(e.description)")
    }
}
```

\
\
<a name="is-speakerphone"></a>

## `speakerphone()`

### Description

Returns information whether speakerphone is enabled.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - `true` if the speakerphone is enabled,
  otherwise `false`.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
// toggle speakerphone depending on the current state
call.speakerphone(!call.speakerphone())
```

\
\
<a name="send-dtmf"></a>

## `sendDTMF(_ dtmf)`

### Description

Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments

- `dtmf`: [`String`](https://developer.apple.com/documentation/swift/string) - One of the allowed DTMF characters:
  - digits: `0` to `9`
  - letters: `A` to `D`
  - symbols: `*` and `#`

### Returns

- `none`

### Throws

- [`DTMFError`](./DTMFError) - Error explaining why sending DTMF failed.

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
call.sendDTMF("9")
```

\
\
<a name="low-data-mode"></a>

## `lowDataMode(enabled)`

### Description

Sets data consumption for audio calls based on the `enabled` argument.
If `enabled` is set to `true`, audio quality will worsen, as data consumption will be lower.

### Arguments

- `enabled`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Bool value which sets the data consumption mode. If set to `true`, data consumption will be lowered, if set to `false`, data consumption will be back to default.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
call.lowDataMode(true)
```

\
\
<a name="hangup"></a>

## `hangup()`

### Description

Hangs up the call, which ends up in both parties receiving the [`CallHangupEvent`](./CallHangupEvent), after 
the hangup is processed by Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `none`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
let call = infobipRTC.getActiveCall()
call.hangup()
```
