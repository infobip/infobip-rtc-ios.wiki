- [`user: ConferenceUser`](#user)

<a name="user"></a>

## `user`

### Description

Getter for the `user` field.

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who unmuted their audio.

### Example

```swift
func onUserUnmuted(userUnmutedEvent: UserUnmutedEvent) {
    os_log("User %@ unmuted their audio.", userUnmutedEvent.user.identity)
}
```
