# `extends` [`Role`](./Role)

- [`init()`](#init)

\
\
<a name="init"></a>

## `init()`

### Description

Creates a new instance of `DefaultRole`.

### Arguments

- `none`

### Returns

- [`DefaultRole`](./DefaultRole) - A new instance of `DefaultRole`

### Example

```swift
let role = DefaultRole()
os_log("Role type is: %@", role.type.rawValue)
```