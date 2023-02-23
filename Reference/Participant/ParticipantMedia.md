- [`init(audio: Audio)`](#init)
- [`audio: Audio`](#audio)

\
\
<a name="init"></a>

## `init(audio)`

### Description

Creates a new instance of `ParticipantMedia` with the sent `audio` information.

### Arguments

- `audio`: [`Audio`](./Audio) - Represents audio information about the participant.

### Returns

- `N/A`

### Example

```swift
let audio = Audio(true, false);
let participantMedia = ParticipantMedia(audio);
os_log("Participant media audio muted: %@, participant media audio deafened: %@", participantMedia.audio.muted, participantMedia.audio.deaf);
```

\
\
<a name="audio"></a>

## `audio`

### Description

Represents the value of the participant's audio information as an [`Audio`](./Audio) object.
