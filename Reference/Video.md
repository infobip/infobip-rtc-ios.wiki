- [`init(blind: Bool)`](#init)
- [`blind: Bool`](#blind)

\
\
<a name="init"></a>

## `init(blind)`

### Description

Creates a new instance of `Video`.

### Arguments

- `blind`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents if the participant is blinded.

### Returns

- `N/A`

### Example

```swift
let video = Video(false);
os_log("Video blinded: %@", video.blind);
```

\
\
<a name="blind"></a>

## `blind`

### Description

Read-only [`boolean`](https://developer.apple.com/documentation/swift/bool) property representing the blind status of a 
participant. Indicates whether the participant is prevented from seeing other participants’ camera videos or screen 
shares in the conference or room call.