- [`init(incomingApplicationCall: IncomingApplicationCall, customData: CustomData)`](#init)
- [`incomingApplicationCall: IncomingApplicationCall`](#incoming-application-call)
- [`customData: CustomData`](#custom-data)
  \
  \
<a name="init"></a>

## `init(incomingApplicationCall: IncomingApplicationCall, customData: CustomData)`

### Description

Creates a new instance of `IncomingApplicationCallEvent`.

### Arguments

- `incomingApplicationCall`: [`IncomingApplicationCall`](./IncomingApplicationCall) - The incoming call object for this
  event.
- `customData`: `CustomData` - Custom data that is defined as an object of key-value string pairs, received with the
  incoming application call.

### Returns

- `none`

### Example

```swift
let incomingApplicationCallEvent = IncomingApplicationCallEvent(incomingApplicationCall: incomingApplicationCall, customData: ["city": "New York"])
```

<a name="incoming-application-call"></a>

## `incomingApplicationCall: IncomingApplicationCall`

### Description

Getter for the `incomingApplicationCall` field.

### Arguments

- `none`

### Returns

- [`IncomingApplicationCall`](./IncomingApplicationCall) -
  Value of the `incomingApplicationCall` field representing the incoming application call.

### Example

```swift
let incomingApplicationCallEvent = IncomingApplicationCallEvent(incomingApplicationCall: incomingApplicationCall, customData: ["city": "New York"])
let incomingApplicationCall = incomingApplicationCallEvent.incomingApplicationCall
os_log("Received an incoming application call from: %s", incomingApplicationCall.from)
incomingApplicationCall.accept()
```

<a name="custom-data"></a>

## `customData: CustomData`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- `CustomData` - Value of the `customData` field, defined as an object of key-value string pairs, containing custom
  additional information received with the incoming application call.

### Example

```swift
let incomingApplicationCallEvent = IncomingApplicationCallEvent(incomingApplicationCall: incomingApplicationCall, customData: ["city": "New York"])
let customData = incomingApplicationCallEvent.customData
os_log("Received an incoming application call with custom data: %s", customData)
```
