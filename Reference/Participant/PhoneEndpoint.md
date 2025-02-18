# `extends` [`Endpoint`](./Endpoint)

- [`init(phoneNumber: String)`](#init)
- [`identifier() -> String`](#identifier)
- [`displayIdentifier() -> String?`](#display-identifier)

\
\
<a name="init"></a>

## `init(phoneNumber)`

### Description

Creates a new instance of `PhoneEndpoint`.

### Arguments

- `phoneNumber`: [`String`](https://developer.apple.com/documentation/swift/string) - Participants phone number on this endpoint

### Returns

- [`PhoneEndpoint`](./PhoneEndpoint) - A new instance of `PhoneEndpoint`

### Example

```swift
let phoneEndpoint = PhoneEndpoint("phoneNumber");
os_log("PhoneEndpoint identifier: %@ and displayIdentifier: %@", phoneEndpoint.identifier(), phoneEndpoint.displayIdentifier());
```

\
\
<a name="identifier"></a>

## `identifier()`

### Description

Returns the value of the identifier on this endpoint represented by the participant's phone number.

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

Returns the value of the display identifier on this endpoint represented by the participant's phone number.

### Arguments

- `none`

### Returns

- [`String?`](https://developer.apple.com/documentation/swift/string) - Display identifier of the participant on this
  endpoint

### Example

```swift
os_log("Display identifier of the participant on this endpoint: %@", endpoint.displayIdentifier());
```
