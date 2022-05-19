- [`users: [ConferenceUser]`](#users)

<a name="users"></a>

## `users`

### Description

Getter for the `users` field.

### Returns

- [`[ConferenceUser]`](./ConferenceUser) - Value of the `users` field representing a list of users who joined the
  conference room.

### Example

```swift
func onJoined(joinedEvent: JoinedEvent) {
    os_log("You have joined the conference. Number of users is: %d", joinedEvent.users.count)
}
```
