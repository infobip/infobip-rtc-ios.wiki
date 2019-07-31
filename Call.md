* [`delegate: CallDelegate?`](#delegate)
* [`status: CallStatus?`](#status)
* [`source()`](#source)
* [`destination()`](#destination)
* [`hangup()`](#hangup)
* [`mute(mute: Bool)`](#mute)
* [`sendDTMF(dtmf: String)`](#sendDTMF)
* [`speakerphone(speakerphone: Bool)`](#speakerphone)

<a name="delegate"></a>
#### `delegate: CallDelegate?`
### Description
Configures delegate for call events. 

### Example
```
func onIncomingCall(incomingCallEvent: IncomingCallEvent) {
    let incomingCall = incomingCallEvent.incomingCall
    incomingCall.delegate = self
}
```

<a name="status"></a>
#### `status`
### Description
Check call status anytime

### Returns
`CallStatus`

### Example
```
let status = outgoingCall.status
```

<a name="source"></a>
#### `source`
### Description
Returns identity of user who made call.

### Arguments
none

### Returns
String - identity

### Example
```
let source = outgoingCall.source()
```

<a name="destination"></a>
#### `destination`
### Description
Returns destination which was called.

### Arguments
none

### Returns
String - destination

### Example
```
let destination = outgoingCall.destination()
```

<a name="hangup"></a>
#### `hangup()`

### Description
Hangs up call, which ends up in both parties receiving hangup event, after hangup is processed by Infobip WebRTC platform.

### Arguments
none

### Returns
none

### Example
```
let token = obtainToken()
let outgoingCall = InfobipRTC.call(CallOptions(token, destination: "Alice", callDelegate: self))
call.hangup()
```


<a name="mute"></a>
#### `mute(mute)`

### Description
Toggles mute option.

### Arguments
`mute`: *Bool* - Whether call should be muted after action or not.

### Returns
none

### Example
```
outgoingCall.mute(true)
```

<a name="sendDTMF"></a>
#### `sendDTMF(dtmf) -> Bool`

### Description
Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments
* `dtmf`: *String* - One of the allowed DTMF characters (digits from `0` to `9`, `*` and `#`).

### Returns
Bool - true if action succeeded or false otherwise

### Example
```
outgoingCall.sendDTMF("9")
```

<a name="speakerphone"></a>
#### `speakerphone(speakerphone)`

### Description
Toggles whether sound should be played on speakerphone or not. When call is started, it is disabled by default.

### Arguments
`speakerphone`: *Bool* - Whether sound should be played on speakerphone or not.

### Returns
none

### Example
```
outgoingCall.speakerphone(true)
```