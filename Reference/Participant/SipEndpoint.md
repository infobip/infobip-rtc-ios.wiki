# `extends` [`Endpoint`](./Endpoint)

- [`init(username: String)`](#init)
- [`identifier() -> String`](#identifier)
- [`displayIdentifier() -> String?`](#display-identifier)

\
\
<a name="init"></a>

## `init(username)`

### Description

Creates a new instance of `SipEndpoint`.

### Arguments

- `username`: [`String`](https://developer.apple.com/documentation/swift/string) - Participants username on this endpoint

### Returns

- [`SipEndpoint`](./SipEndpoint) - A new instance of `SipEndpoint`

### Example

```swift
let sipEndpoint = SipEndpoint("username");
os_log("SipEndpoint identifier: %@ and displayIdentifier: %@", sipEndpoint.identifier(), sipEndpoint.displayIdentifier());
```

\
\
<a name="identifier"></a>

## `identifier()`

### Description

Returns the value of the identifier on this endpoint represented by the participant's username.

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

Returns the value of the display identifier on this endpoint represented by the participant's username.

### Arguments

- `none`

### Returns

- [`String?`](https://developer.apple.com/documentation/swift/string) - Display identifier of the participant on this
  endpoint

### Example

```swift
os_log("Display identifier of the participant on this endpoint: %@", endpoint.displayIdentifier());
```