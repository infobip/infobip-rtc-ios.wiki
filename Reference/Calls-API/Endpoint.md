- [`identifier() -> String`](#identifier)
- [`displayIdentifier() -> String?`](#display-identifier)
\
\
<a name="identifier"></a>

## `identifier() -> String`

### Description

Returns the value of the participant's identifier on this endpoint as a [`String`](https://developer.apple.com/documentation/swift/string).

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

## `displayIdentifier() -> String?`

### Description

Returns the value of the participant's display identifier on this endpoint as a [`String`](https://developer.apple.com/documentation/swift/string).

### Arguments

- `none`

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) -
Display identifier of the participant on this endpoint

### Example

```swift
os_log("Display identifier of the participant on this endpoint: %@", endpoint.displayIdentifier());
```
