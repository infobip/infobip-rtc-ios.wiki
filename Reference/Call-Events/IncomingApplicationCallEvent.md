- [`incomingApplicationCall: IncomingApplicationCall`](#incoming-application-call)
- [`customData: CustomData`](#custom-data)

\
\
<a name="incoming-application-call"></a>

## `incomingApplicationCall`

### Description

Getter for the `incomingApplicationCall` field.

### Returns

- `incomingApplicationCall`: [`IncomingApplicationCall`](./IncomingApplicationCall) - The incoming call object for this
  event.

### Example

```swift
func onIncomingApplicationCall(_ incomingApplicationCallEvent: IncomingApplicationCallEvent) {
  let incomingApplicationCall = incomingApplicationCallEvent.incomingApplicationCall
  os_log("Received an incoming application call from: %s", incomingApplicationCall.from)
  incomingApplicationCall.accept()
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
func onIncomingApplicationCall(_ incomingApplicationCallEvent: IncomingApplicationCallEvent) {
  let customData = incomingApplicationCallEvent.customData
  os_log("Received an incoming application call with custom data: %s", customData)
}
```
