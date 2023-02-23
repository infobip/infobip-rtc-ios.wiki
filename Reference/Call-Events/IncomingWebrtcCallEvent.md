- [`incomingWebrtcCall: IncomingWebrtcCall`](#incoming-webrtc-call)
- [`customData: CustomData`](#custom-data)

\
\
<a name="incoming-webrtc-call"></a>

## `incomingWebrtcCall`

### Description

Getter for the `incomingWebrtcCall` field.

### Returns

- `incomingWebrtcCall`: [`IncomingWebrtcCallEvent`](./IncomingWebrtcCallEvent) - The incoming call object for this
  event.

### Example

```swift
func onIncomingApplicationCall(_ incomingWebrtcCallEvent: IncomingWebrtcCallEvent) {
  let incomingWebrtcCall = incomingWebrtcCallEvent.incomingWebrtcCall
  os_log("Received an incoming WebRTC call from: %s", incomingWebrtcCall.source().identifer())
  incomingWebrtcCall.accept()
}
```

\
\
<a name="custom-data"></a>

## `customData`

### Description

Getter for the `customData` field.

### Returns

- `customData`: [`CustomData`](./CustomData) - Value of the `customData` field, defined as an object of key-value string pairs, containing custom
  additional information received with the incoming application call.

### Example

```swift
func onIncomingApplicationCall(_ incomingWebrtcCallEvent: IncomingApplicationCallEvent) {
  let customData = incomingWebrtcCallEvent.customData
  os_log("Received an incoming WebRTC call with custom data: %s", customData)
}
```
