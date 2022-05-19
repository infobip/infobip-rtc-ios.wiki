- [`user: ConferenceUser`](#user)

<a name="user"></a>

## `user`

### Description

Getter for the `user` field.

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who stopped sharing their
  screen.

### Example

```swift
func onUserScreenShareRemovedEvent(userScreenShareRemovedEvent: UserScreenShareRemovedEvent) {
    os_log("User %@ stopped sharing their screen.", userScreenShareRemovedEvent.user.identity)
}
```
