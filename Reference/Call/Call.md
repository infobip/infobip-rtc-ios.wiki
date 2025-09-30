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
- [`mute(_ shouldMute: Bool) throws -> Void`](#mute)
- [`muted() -> Bool`](#muted)
- [`speakerphone(_ speakerphone: Bool, _ completionHandler: @escaping (Error?) -> Void)`](#speakerphone)
- [`speakerphone() -> Bool`](#is-speakerphone)
- [`sendDTMF(_ dtmf: String) throws -> Void`](#send-dtmf)
- [`audioQualityMode(_ mode: AudioQualityMode) -> Void`](#set-audio-quality-mode)
- [`audioQualityMode() -> AudioQualityMode`](#audio-quality-mode)
- [`hangup()`](#hangup)

\
\
<a name="status"></a>

## `status`

### Description

Read-only property representing the [status](./CallStatus) of the call.

### Example

```swift
// Retrieve the active call and get the status
let call = getInfobipRTCInstance().getActiveCall()
let status = call?.status
```

\
\
<a name="network-quality-event-listener"></a>

## `networkQualityEventListener`

### Description

Writable property representing the [event listener](./NetworkQualityEventListener) for local network quality events.

### Example

```swift
// Retrieve the active call
let call = getInfobipRTCInstance().getActiveCall()

// Set the network quality event listener to be handled by 'self'
call?.networkQualityEventListener = self

// Get the network quality event listener
let networkQualityEventListener = call?.networkQualityEventListener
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
// Retrieve the active call and get the audio device manager
let call = getInfobipRTCInstance().getActiveCall()
let audioDeviceManager = call?.audioDeviceManager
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
// Retrieve the active call and get the call ID
let call = getInfobipRTCInstance().getActiveCall()
let callId = call?.id()
```

\
\
<a name="duration"></a>

## `duration()`

### Description

Returns call duration in seconds calculated from the time call was established. `0` if the call has not been established
yet.

### Arguments

- `none`

### Returns

- [`Int`](https://developer.apple.com/documentation/swift/int) - Call duration in seconds

### Example

```swift
// Retrieve the active call
let call = getInfobipRTCInstance().getActiveCall()

// Define a function to handle the hangup event
func onHangup(_ callHangupEvent: CallHangupEvent) {
    // Get the duration of the active call
    let duration = call?.duration()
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
// Retrieve the active call and get the start time
let call = getInfobipRTCInstance().getActiveCall()
let startTime = call?.startTime()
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
// Retrieve the active call
let call = getInfobipRTCInstance().getActiveCall()

// Define a function to handle the call established event
func onEstablished(_ callEstablishedEvent: CallEstablishedEvent) {
    // Get the establish time of the active call
    let establishTime = call?.establishTime()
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
// Retrieve the active call
let call = getInfobipRTCInstance().getActiveCall()

// Define a function to handle the hangup event
func onHangup(_ callHangupEvent: CallHangupEvent) {
    // Get the end time of the active call
    let endTime = call?.endTime()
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
// Retrieve the active call and get the source endpoint
let call = getInfobipRTCInstance().getActiveCall()
let source = call?.source()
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
// Retrieve the active call and get the destination endpoint
let call = getInfobipRTCInstance().getActiveCall()
let destination = call?.destination()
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
// Retrieve the active call and get the counterpart endpoint
let call = getInfobipRTCInstance().getActiveCall()
let counterpart = call?.counterpart()
```

\
\
<a name="mute"></a>

## `mute(shouldMute)`

### Description

Mutes or unmutes the local participant’s microphone during an active call.

### Arguments

- `shouldMute`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Indicates whether the local
  participant’s microphone should be muted (`true`) or unmuted (`false`).

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why the mute operation failed.

### Example

```swift
if let call = getInfobipRTCInstance().getActiveCall() {
    do {
        // Mute the active call
        try call.mute(true)
    } catch {
       print("Error: \(error)")
   }
}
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
// Retrieve the active call and check if it's muted
let call = getInfobipRTCInstance().getActiveCall()
let muted = call?.muted()
```

\
\
<a name="speakerphone"></a>

## `speakerphone(speakerphone, completionHandler)`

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
// Enable speakerphone for the active call
let call = getInfobipRTCInstance().getActiveCall()
call?.speakerphone(true) { error in
    // Handle any errors that may occur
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
// Retrieve the active call and check if speakerphone is enabled
let call = getInfobipRTCInstance().getActiveCall()
let speakerphoneEnabled = call?.speakerphone()
```

\
\
<a name="send-dtmf"></a>

## `sendDTMF(dtmf)`

### Description

Simulates a key press by sending a DTMF (Dual-Tone Multi-Frequency) signal to the remote participant.

### Arguments

- `dtmf`: [`String`](https://developer.apple.com/documentation/swift/string) - One of the allowed DTMF characters:
    - digits: `0` to `9`
    - letters: `A` to `D`
    - symbols: `*` and `#`

### Returns

- `N/A`

### Throws

- [`ApplicationCallError`](./ApplicationCallError) - Provides details about why the DTMF sending operation failed.

### Example

```swift
if let call = getInfobipRTCInstance().getActiveCall() {
    do {
        // Send DTMF tone "9" through the active call
        try call.sendDTMF("9")
    } catch {
       print("Error: \(error)")
   }
}
```

\
\
<a name="set-audio-quality-mode"></a>

## `audioQualityMode(mode)`

### Description

Sets the audio quality mode to a given enum value.

### Arguments

- `mode`: [`AudioQualityMode`](./AudioQualityMode) - Enum value that corresponds to the audio quality mode.

### Returns

- `N/A`

### Example

```swift
// Set the audio quality mode to low data for the active call
let call = getInfobipRTCInstance().getActiveCall()
call?.audioQualityMode(.lowData)
```

\
\
<a name="audio-quality-mode"></a>

## `audioQualityMode()`

### Description

Returns the audio quality mode that is used during the call.

### Arguments

- `none`

### Returns

- [`AudioQualityMode`](./AudioQualityMode) - Enum value that corresponds to the audio quality mode.

### Example

```swift
// Retrieve the active call audio quality mode
let call = getInfobipRTCInstance().getActiveCall()
let audioQualityMode = call?.audioQualityMode()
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
// Hang up the active call
let call = getInfobipRTCInstance().getActiveCall()
call?.hangup()
```
