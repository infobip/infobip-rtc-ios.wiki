* [`init(identity: String, displayName: String?)`](#init)
\
\
<a name="init"></a>
#### `User(identity, displayName?)`

### Description
Creates User instance used for `source()` and `destination()` methods.

### Arguments
* `identity: String` - Representing identity of the registered User
* `displayName: String?` - Representing what should be displayed on the device at call receiving end

### Example
let caller = User(identity: "Alice", displayName: "Alice Jones")