- [`user: ConferenceUser`](#user)

<a name="user"></a>

## `user`

### Description

Getter for the `user` field.

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who turned off their camera.

### Example

```swift
func onUserCameraVideoRemoved(userCameraVideoRemovedEvent: UserCameraVideoRemovedEvent) {
    os_log("User %@ disabled their camera video.", userCameraVideoRemovedEvent.user.identity)
}
```
