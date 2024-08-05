- [`init(_ applicationId: String, _ entityId: String)`](#init)
- [`applicationId: String`](#application-id)
- [`entityId: String`](#entity-id)

\
\
<a name="init"></a>

## `init(applicationId, entityId)`

### Description

Creates an instance of the `PlatformOptions`.

### Arguments

- `applicationId`: [`String`](https://developer.apple.com/documentation/swift/string) - Optional value representing the
  identifier of the application that the call should be associated with.
- `entityId`: [`String`](https://developer.apple.com/documentation/swift/string) - Optional value representing the
  identifier of the entity that the call should be associated with.

### Returns

- [`PlatformOptions`](./PlatformOptions) - Instance of the `PlatformOptions`.

### Example

```swift
let platformOptions = PlatformOptions("my-application-id", "my-entity-id")
```

\
\
<a name="application-id"></a>

## `applicationId`

### Description

Getter for the `applicationId` field.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value representing the
  identifier of the application that the call should be associated with.

### Example

```swift
let applicationId = PlatformOptions().applicationId
```

\
\
<a name="entity-id"></a>

## `entityId`

### Description

Getter for the `entityId` field.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Value representing the
  identifier of the entity that the call should be associated with.

### Example

```swift
let entityId = PlatformOptions().entityId
```
