The [`InfobipRTC`](./InfobipRTC) client is a protocol which allows you to connect to the Infobip platform, make calls 
to others and receive incoming calls. It is the starting point of using the SDK. Therefore, we provide a dedicated 
function to both create and retrieve an instance of the InfobipRTC client.

### Swift Usage:

In Swift, a global function is available to create and retrieve an instance of the InfobipRTC client. Developers can use 
the following code snippet:

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
```

### Objective-C Usage:

In Objective-C, a static function to create and retrieve an instance of the InfobipRTC client is introduced to the 
InfobipRTCFactory class. Developers can use the following code snippet:

```objc
let infobipRTC: InfobipRTC = InfobipRTCFactory.getInfobipRTCInstance()
```

