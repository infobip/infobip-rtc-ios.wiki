- [`init(muted: Bool, deaf: Bool)`](#init)
- [`muted: Bool`](#muted)
- [`deaf: Bool`](#deaf)

\
\
<a name="init"></a>

## `init(muted, deaf)`

### Description

Creates a new instance of `Audio`.

### Arguments

- `muted`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents if the participant is muted.
- `deaf`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents if participant's audio is deafened.

### Returns

- `N/A`

### Example

```swift
let audio = Audio(true, false);
os_log("Audio muted: %@, audio deafened: %@", audio.muted, audio.deaf);
```

\
\
<a name="muted"></a>

## `muted`

### Description

Getter for the `muted` field.

### Returns

- `muted`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents the status of the participant
  being muted.

\
\
<a name="deaf"></a>

## `deaf`

### Description

Getter for the `deaf` field.

### Returns

- `deaf`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents the status of the participant's 
  audio being deafened.

