# `extends` [`ApplicationCall`](./ApplicationCall)

- [`from: String`](#from)
- [`fromDisplayName: String?`](#from-display-name)
- [`accept()`](#accept)
- [`accept(_ callOptions: CallOptions)`](#accept-with-call-options)
- [`decline()`](#decline)
- [`decline(_ declineOptions: DeclineOptions)`](#decline-with-decline-options)

\
\
<a name="from"></a>

## `from: String`

Represents the identifier of the caller that made the call.

\
\
<a name="from-display-name"></a>

## `fromDisplayName: String?`

Represents the display identifier of the caller that made the call.

\
\
<a name="accept"></a>

## `accept()`

### Description

Accepts incoming application call, which ends up in the call being connected to your application.

### Arguments

- `none`

### Returns

- `none`

### Example

```swift
incomingApplicationCall.accept()
```

\
\
<a name="accept-with-call-options"></a>

## `accept(_ callOptions: CallOptions)`

### Description

Accepts incoming application call, which ends up in the call being connected to your application.
This method overrides call options and lets you accept call with different ones.

### Arguments

- `callOptions`: [`CallOptions`](./CallOptions) - Call options.

### Returns

- `none`

### Example

```swift
let callOptions = CallOptions(video: true)
incomingApplicationCall.accept(callOptions)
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

- `none`

### Example

```swift
incomingApplicationCall.decline()
```
\
\
<a name="decline-with-decline-options"></a>

## `decline(_ declineOptions: DeclineOptions)`

### Description

Declines an incoming call, with an option do decline it on all devices.

### Arguments

- `declineOptions`: [`DeclineOptions`](./DeclineOptions) - Optional additional option to decline an incoming call on all devices.

### Returns

- `none`

### Example

```swift
incomingApplicationCall.decline(DeclineOptions(true))
```