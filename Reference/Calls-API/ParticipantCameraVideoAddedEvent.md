- [`init(_ participant: Participant, track: VideoTrack)`](#init)
- [`participant: Participant`](#participant)
- [`track: VideoTrack`](#track)
\
\
<a name="init"></a>

## `init(_ participant: Participant, track: VideoTrack)`

### Description

Creates a new instance of `ParticipantCameraVideoAddedEvent` which contains data about the added remote camera video and which
specific participant added it.

### Arguments

- `participant`: [`Participant`](./Participant) - Represents the participant that turned on their camera video.
- `track`: [`VideoTrack`](./VideoTrack) - Represents the participant's camera video track that was added.

### Returns

- `none`

\
\
<a name="participant"></a>

## `participant: Participant`

Represents the participant that turned on their camera video.

\
\
<a name="track"></a>

## `track: VideoTrack`

Represents the participant's camera video track that was added.
