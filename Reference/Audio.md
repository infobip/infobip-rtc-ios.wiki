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

Read-only [`boolean`](https://developer.apple.com/documentation/swift/bool) property representing the mute status of a participant.

\
\
<a name="deaf"></a>

## `deaf`

### Description

Read-only [`boolean`](https://developer.apple.com/documentation/swift/bool) property representing the deaf status of a participant.
