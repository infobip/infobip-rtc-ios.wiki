# `extends` [`Role`](./Role)

- [`init(advise: [String])`](#init)

\
\
<a name="init"></a>

## `init(advise)`

### Description

Creates a new instance of `AdvisorRole`.

### Arguments

- `advise`: [String](https://developer.apple.com/documentation/swift/string) - Array of call IDs advised by this 
  participant.

### Returns

- [`AdvisorRole`](./AdvisorRole) - A new instance of `AdvisorRole`

### Example

```swift
let role = AdvisorRole(["sample-call-id"])
os_log("Role type is: %@, this participant is advising: %@", role.type.rawValue, role.advise.joined(separator: ", "))
```