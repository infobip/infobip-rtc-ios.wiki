- [`init(audio: Audio)`](#init)
- [`audio: Audio`](#audio)
- [`video: Video`](#video)

\
\
<a name="init"></a>

## `init(audio, video)`

### Description

Creates a new instance of `ParticipantMedia` with the sent `audio` and `video` information.

### Arguments

- `audio`: [`Audio`](./Audio) - Represents audio information about the participant.
- `video`: [`Video`](./Video) - Represents video information about the participant.

### Returns

- `N/A`

### Example

```swift
let audio = Audio(true, false);
let video = Video(false);
let participantMedia = ParticipantMedia(audio, video);
os_log("Participant media audio muted: %@, participant media audio deafened: %@, participant media video blinded: %@", participantMedia.audio.muted, participantMedia.audio.deaf, participantMedia.video.blind);
```

\
\
<a name="audio"></a>

## `audio`

### Description

Represents the value of the participant's audio information as an [`Audio`](./Audio) object.

\
\
<a name="video"></a>

## `video`

### Description

Represents the value of the participant's video information as a [`Video`](./Video) object.
