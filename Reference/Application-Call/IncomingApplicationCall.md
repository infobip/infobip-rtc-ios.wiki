# `extends` [`ApplicationCall`](./ApplicationCall)

- [`from: String`](#from)
- [`fromDisplayName: String?`](#from-display-name)
- [`accept()`](#accept)
- [`accept(_ applicationCallOptions: ApplicationCallOptions)`](#accept-with-application-call-options)
- [`decline()`](#decline)
- [`decline(_ declineOptions: DeclineOptions)`](#decline-with-decline-options)

\
\
<a name="from"></a>

## `from`

### Description

Getter for the `from` field.

### Returns

- `from`: [`String`](https://developer.apple.com/documentation/swift/string) - Represents the identifier of the caller 
  that made the call.

\
\
<a name="from-display-name"></a>

## `fromDisplayName`

### Description

Getter for the `fromDisplayName` field.

### Returns

- `fromDisplayName`: [`String?`](https://developer.apple.com/documentation/swift/string) - Represents an optional display 
  identifier of the caller that made the call.

\
\
<a name="accept"></a>

## `accept()`

### Description

Accepts incoming application call, which ends up in the call being connected to your application.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
incomingApplicationCall.accept()
```

\
\
<a name="accept-with-application-call-options"></a>

## `accept(applicationCallOptions)`

### Description

Accepts incoming application call, which ends up in the call being connected to your application.
This method overrides application call options and lets you accept call with different ones.

### Arguments

- `applicationCallOptions`: [`ApplicationCallOptions`](./ApplicationCallOptions) - Application call options.

### Returns

- `N/A`

### Example

```swift
let applicationCallOptions = ApplicationCallOptions(video: true)
incomingApplicationCall.accept(applicationCallOptions)
```

\
\
<a name="decline"></a>

## `decline()`

### Description

Declines incoming call.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```swift
incomingApplicationCall.decline()
```

\
\
<a name="decline-with-decline-options"></a>

## `decline(declineOptions)`

### Description

Declines an incoming call, with an option do decline it on all devices.

### Arguments

- `declineOptions`: [`DeclineOptions`](./DeclineOptions) - Optional additional option to decline an incoming call on all devices.

### Returns

- `N/A`

### Example

```swift
incomingApplicationCall.decline(DeclineOptions(true))
```