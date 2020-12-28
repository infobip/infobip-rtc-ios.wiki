* [`init(token: String)`](#init)
\
\
<a name="init"></a>
#### `InfobipSimulator(token)`

### Description
Creates simulated PKPushRegistry instance used for testing calls on simulator.

### Arguments
* `token: String` - Token used for authentication and receiving calls

### Example
```
let token = obtainToken()
let pushRegistry = InfobipSimulator(token: token)
```