# `extends` [`Role`](./Role)

- [`init()`](#init)

\
\
<a name="init"></a>

## `init()`

### Description

Creates a new instance of `ListenerRole`.

### Arguments

- `none`

### Returns

- [`ListenerRole`](./ListenerRole) - A new instance of `ListenerRole`

### Example

```swift
let role = ListenerRole()
os_log("Role type is: %@", role.type.rawValue)
```