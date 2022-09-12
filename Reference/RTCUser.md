- [`identity: String`](#identity)
- [`displayName: String?`](#display-name)

<a name="identity"></a>

## `identity`

### Description

Getter for the `identity` field.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `identity` field representing the
  identity of user (source or destination).

### Example

```swift
let source = call.source()
let identity = source.identity
```

<a name="display-name"></a>

## `displayName`

### Description

Getter for the `displayName` field.

### Returns

- [`String?`](https://developer.apple.com/documentation/swift/string) - Value of the `displayName` field representing
  what should be displayed on the device at the call receiving end. `nil` if display name is not set.

### Example

```swift
let source = call.source()
let displayName = source.displayName
```
