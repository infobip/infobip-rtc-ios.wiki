- [`user: ConferenceUser`](#user)

<a name="user"></a>

## `user`

### Description

Getter for the `user` field.

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who left the conference room.

### Example

```swift
func onUserLeft(userLeftEvent: UserLeftEvent) {
    os_log("User %@ left the conference.", userLeftEvent.user.identity)
}
```
