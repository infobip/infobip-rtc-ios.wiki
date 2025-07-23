# `extends` [`Role`](./Role)

- [`init()`](#init)

\
\
<a name="init"></a>

## `init()`

### Description

Creates a new instance of `MonitorRole`.

### Arguments

- `none`

### Returns

- [`MonitorRole`](./MonitorRole) - A new instance of `MonitorRole`

### Example

```swift
let role = MonitorRole()
os_log("Role type is: %@", role.type.rawValue)
```