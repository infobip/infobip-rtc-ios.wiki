# `extends` [`Endpoint`](./Endpoint)

- [`init(username: String)`](#init)
\
\
<a name="init"></a>

## `init(username: String)`

### Description

Creates a new instance of `SipEndpoint`.

### Arguments

- `username`: [`String`](https://developer.apple.com/documentation/swift/string) - Participants username on this endpoint

### Returns

- `none`

### Example

```swift
let sipEndpoint = SipEndpoint("username");
os_log("SipEndpoint identifier: %@ and displayIdentifier: %@", sipEndpoint.identifier(), sipEndpoint.displayIdentifier());
```
