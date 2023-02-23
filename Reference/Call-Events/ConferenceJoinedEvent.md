- [`id: String`](#id)
- [`name: String`](#name)
- [`participants: [Participant]`](#participants)

\
\
<a name="id"></a>

## `id`

### Description

Getter for the `id` field.

### Returns

- `id`: [`String`](https://developer.apple.com/documentation/swift/string) - Represents the id of the conference that 
  was joined, for which this event has been received.

### Example

```swift
func onConferenceJoined(_ conferenceJoinedEvent: ConferenceJoinedEvent) {
    os_log("The id of the conference is %@.", conferenceJoinedEvent.id)
}
```

\
\
<a name="name"></a>

## `name`

### Description

Getter for the `name` field.

### Returns

- `id`: [`String`](https://developer.apple.com/documentation/swift/string) - Represents the name of the conference that 
  has been joined, for which this event has been received.

### Example

```swift
func onConferenceJoined(_ conferenceJoinedEvent: ConferenceJoinedEvent) {
    os_log("The name of the conference is %@.", conferenceJoinedEvent.name)
}
```

\
\
<a name="participants"></a>

## `participants`

### Description

Getter for the `participants` field.

### Returns

- `participants`: [`[Participant]`](./Participant) - Represents the list of participants already inside of the conference,
  for which this event has been received.

### Example

```swift
func onConferenceJoined(_ conferenceJoinedEvent: ConferenceJoinedEvent) {
    os_log("There are currently %d participants in the conference.", conferenceJoinedEvent.participants.count)
}
```


