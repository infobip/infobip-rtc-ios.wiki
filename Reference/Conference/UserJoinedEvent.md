- [`user: ConferenceUser`](#user)

<a name="user"></a>

## `user`

### Description

Getter for the `user` field.

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who joined the conference room.

### Example

```swift
func onUserJoined(userJoinedEvent: UserJoinedEvent) {
    os_log("User %@ joined the conference.", userJoinedEvent.user.identity)
}
```
