# `extends` [`Endpoint`](./Endpoint)

- [`init(phoneNumber: String)`](#init)
\
\
<a name="init"></a>

## `init(phoneNumber: String)`

### Description

Creates a new instance of `PhoneEndpoint`.

### Arguments

- `phoneNumber`: [`String`](https://developer.apple.com/documentation/swift/string) - Participants phone number on this endpoint

### Returns

- `none`

### Example

```swift
let phoneEndpoint = PhoneEndpoint("phoneNumber");
os_log("PhoneEndpoint identifier: %@ and displayIdentifier: %@", phoneEndpoint.identifier(), phoneEndpoint.displayIdentifier());
```
