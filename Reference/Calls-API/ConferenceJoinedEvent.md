- [`init(_ id: String, _ name: String, _ participants: [Participant])`](#init)
- [`id: String`](#id)
- [`name: String`](#name)
- [`participants: [Participant]`](#participants)
\
\
<a name="init"></a>

## `init(_ id: String, _ name: String, _ participants: [Participant])`

### Description

Creates a new instance of `ConferenceJoinedEvent` which contains data about the conference that has been joined.
Contains data about the conference id, name, and the participants already inside the conference.

### Arguments

- `id`: [`String`](https://developer.apple.com/documentation/swift/string) - Represents the id of the conference that was joined, for
which this event has been received.
- `name`: [`String`](https://developer.apple.com/documentation/swift/string) - Represents the name of the conference that has been
joined, for which this event has been received.
- `participants`: [`[Participant]`](./Participant) - Represents the list of participants already inside of the conference,
for which this event has been received.

### Returns

- `none`

\
\
<a name="id"></a>

## `id: String`

Represents the id of the conference that was joined, for
which this event has been received.

\
\
<a name="name"></a>

## `name: String`

Represents the name of the conference that has been
joined, for which this event has been received.

\
\
<a name="participants"></a>

## `participants: [Participant]`

Represents the list of participants already inside of the conference,
for which this event has been received.
