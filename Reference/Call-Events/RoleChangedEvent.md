- [`role: Role`](#role)

\
\
<a name="role"></a>

## `role`

### Description

Getter for the `role` field.

### Returns

- [`Role`](./Role) - Represents the new role that has been assigned to the local participant.

### Example

```swift
func onRoleChanged(_ roleChangedEvent: RoleChangedEvent) {
    os_log("Role of the local participant has changed to %@.", roleChangedEvent.role.type.rawValue)
}
```