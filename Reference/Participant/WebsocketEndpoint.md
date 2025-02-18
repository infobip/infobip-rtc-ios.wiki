# `extends` [`Endpoint`](./Endpoint)

- [`init(identifier: String, websocketEndpointConfigId: String)`](#init)
- [`identifier() -> String`](#identifier)
- [`displayIdentifier() -> String?`](#display-identifier)
- [`websocketEndpointConfigId() -> String`](#websocket-endpoint-config-id)

\
\
<a name="init"></a>

## `init(identifier, websocketEndpointConfigId)`

### Description

Creates a new instance of `WebsocketEndpoint`.

### Arguments

- `identifier`: [`String`](https://developer.apple.com/documentation/swift/string) - Participants identifier on this endpoint
- `websocketEndpointConfigId`: [`String`](https://developer.apple.com/documentation/swift/string) - ID of your websocket endpoint configuration.

### Returns

- [`WebsocketEndpoint`](./WebsocketEndpoint) - A new instance of `WebsocketEndpoint`

### Example

```swift
let webrtcEndpoint = WebsocketEndpoint("identifier", "websocketEndpointConfigId");
os_log("WebrtcEndpoint identifier: %@ and displayIdentifier: %@", webrtcEndpoint.identifier(), webrtcEndpoint.displayIdentifier());
```

\
\
<a name="identifier"></a>

## `identifier()`

### Description

Returns the value of the identifier on this endpoint represented by the participant's identifier.

### Arguments

- `none`

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) -
  Identifier of the participant on this endpoint

### Example

```swift
os_log("Identifier of the participant on this endpoint: %@", endpoint.identifier());
```

\
\
<a name="display-identifier"></a>

## `displayIdentifier()`

### Description

Returns the value of the display identifier on this endpoint represented by the participant's identifier.

### Arguments

- `none`

### Returns

- [`String?`](https://developer.apple.com/documentation/swift/string) - Display identifier of the participant on this
  endpoint

### Example

```swift
os_log("Display identifier of the participant on this endpoint: %@", endpoint.displayIdentifier());
```

\
\
<a name="websocket-endpoint-config-id"></a>

## `websocketEndpointConfigId()`

### Description

Returns the value of the ID of your websocket endpoint configuration as a
[`String`](https://developer.apple.com/documentation/swift/string).

### Arguments

- `none`

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) -
  ID of your websocket endpoint configuration

### Example

```swift
os_log("ID of your websocket endpoint configuration: %@", endpoint.websocketEndpointConfigId());
```