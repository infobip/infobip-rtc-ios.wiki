# `extends` [`Endpoint`](./Endpoint)

- [`init(identity: String, displayName: String?)`](#init)
- [`identifier() -> String`](#identifier)
- [`displayIdentifier() -> String?`](#display-identifier)

\
\
<a name="init"></a>

## `init(identity, displayIdentifier)`

### Description

Creates a new instance of `WebrtcEndpoint`.

### Arguments

- `identity`: [`String`](https://developer.apple.com/documentation/swift/string) - Participant's identity
- `displayName`: [`String?`](https://developer.apple.com/documentation/swift/string) - Participant's display name

### Returns

- [`WebrtcEndpoint`](./WebrtcEndpoint) - A new instance of `WebrtcEndpoint`

### Example

```swift
let webrtcEndpoint = WebrtcEndpoint("identity", "displayName");
os_log("WebrtcEndpoint identifier: %@ and displayIdentifier: %@", webrtcEndpoint.identifier(), webrtcEndpoint.displayIdentifier());
```

\
\
<a name="identifier"></a>

## `identifier()`

### Description

Returns the value of the identifier on this endpoint represented by the participant's identity.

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

Returns the value of the display identifier on this endpoint represented by the participant's display name.

### Arguments

- `none`

### Returns

- [`String?`](https://developer.apple.com/documentation/swift/string) - Display identifier of the participant on this
  endpoint

### Example

```swift
os_log("Display identifier of the participant on this endpoint: %@", endpoint.displayIdentifier());
```
