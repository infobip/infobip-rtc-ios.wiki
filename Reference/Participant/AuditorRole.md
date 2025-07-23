# `extends` [`Role`](./Role)

- [`init()`](#init)

\
\
<a name="init"></a>

## `init()`

### Description

Creates a new instance of `AuditorRole`.

### Arguments

- `none`

### Returns

- [`AuditorRole`](./AuditorRole) - A new instance of `AuditorRole`

### Example

```swift
let role = AuditorRole()
os_log("Role type is: %@", role.type.rawValue)
```