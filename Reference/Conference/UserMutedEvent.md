- [`user: ConferenceUser`](#user)

<a name="user"></a>

## `user`

### Description

Getter for the `user` field.

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who muted their audio.

### Example

```swift
func onUserMuted(userMutedEvent: UserMutedEvent) {
    os_log("User %@ muted their audio.", userMutedEvent.user.identity)
}
```
