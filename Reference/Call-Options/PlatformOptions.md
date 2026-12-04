- [`init(applicationId: String? = nil, entityId: String? = nil)`](#init)
- [`applicationId: String?`](#application-id)
- [`entityId: String?`](#entity-id)

\
\
<a name="init"></a>

## `init(applicationId, entityId)`

### Description

Creates an instance of the `PlatformOptions`.

### Arguments

- `applicationId`: [`String?`](https://developer.apple.com/documentation/swift/string) - Optional identifier of the
  CPaaS X application that the call should be associated with. Defaults to `nil`.
- `entityId`: [`String?`](https://developer.apple.com/documentation/swift/string) - Optional identifier of the
  CPaaS X entity that the call should be associated with. Defaults to `nil`.

### Returns

- [`PlatformOptions`](./PlatformOptions) - Instance of the `PlatformOptions`.

### Example

```swift
let platformOptions = PlatformOptions(applicationId: "my-application-id", entityId: "my-entity-id")

// Either identifier can be omitted.
let applicationOnlyOptions = PlatformOptions(applicationId: "my-application-id")
let entityOnlyOptions = PlatformOptions(entityId: "my-entity-id")
let defaultOptions = PlatformOptions() // Both identifiers are nil.
```

\
\
<a name="application-id"></a>

## `applicationId`

### Description

Getter for the `applicationId` field.

### Returns

- [`String?`](https://developer.apple.com/documentation/swift/string) - Identifier of the CPaaS X application that
  the call should be associated with, or `nil` if no application identifier was provided.

### Example

```swift
let platformOptions = PlatformOptions(applicationId: "my-application-id")
let applicationId = platformOptions.applicationId
```

\
\
<a name="entity-id"></a>

## `entityId`

### Description

Getter for the `entityId` field.

### Returns

- [`String?`](https://developer.apple.com/documentation/swift/string) - Identifier of the CPaaS X entity that
  the call should be associated with, or `nil` if no entity identifier was provided.

### Example

```swift
let platformOptions = PlatformOptions(entityId: "my-entity-id")
let entityId = platformOptions.entityId
```
