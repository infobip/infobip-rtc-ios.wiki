# `extends` [`Endpoint`](./Endpoint)

- [`init(identifier: String, displayIdentifier: String)`](#init)
\
\
<a name="init"></a>

## `init(identifier: String, displayIdentifier: String)`

### Description

Creates a new instance of `WebrtcEndpoint`.

### Arguments

- `identifier`: [`String`](https://developer.apple.com/documentation/swift/string) - Participants identifier on this endpoint
- `displayIdentifier`: [`String`](https://developer.apple.com/documentation/swift/string) - Participants display identifier on this endpoint

### Returns

- `none`

### Example

```swift
let webrtcEndpoint = WebrtcEndpoint("identifier", "displayIdentifier");
os_log("WebrtcEndpoint identifier: %@ and displayIdentifier: %@", webrtcEndpoint.identifier(), webrtcEndpoint.displayIdentifier());
```
