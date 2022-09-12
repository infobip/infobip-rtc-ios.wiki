- [`identity: String`](#identity)
- [`displayName: String?`](#display-name)
- [`muted: Bool`](#muted)

<a name="identity"></a>

## `identity`

### Description

Getter for the `identity` field.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value of the `identity` field representing the
  identity of the conference room participant.

### Example

```swift
let user = conference.users()[0]
let identity = user.identity
```

<a name="display-name"></a>

## `displayName`

### Description

Getter for the `displayName` field.

### Returns

- [`String?`](https://developer.apple.com/documentation/swift/string) - Value of the `displayName` field representing
  what should be displayed on other conference room participants devices. `nil` if display name is not set.

### Example

```swift
let user = conference.users()[0]
let displayName = user.displayName
```

<a name="muted"></a>

## `muted`

### Description

Getter for the `muted` field.

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool)  - `true` if user's audio is muted, otherwise `false`.

### Example

```swift
let user = conference.users()[0]
let isMuted = user.muted
```
