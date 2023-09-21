- [`onPrepareForReconnect(_ reconnectingCallId: String, _ reconnectingCallOptions: ApplicationCallOptions) -> ApplicationCallOptions`](#on-prepare-for-reconnect)

\
\
<a name="on-prepare-for-reconnect"></a>

## `onPrepareForReconnect(reconnectingCallId, reconnectingCallOptions)`

### Description

Method used to prepare the [`ApplicationCallOptions`](./ApplicationCallOptions) used for the reconnected call. 

Generally, you can use this to add some custom data necessary for handling the flow of the reconnected call on your
backend application, but you can also change other options (such as audio or video).

For example, you might add the `reconnectingCallId` to the custom data, which you can use on your backend application
to check whether the old (reconnecting) call is still in conference, and kick it before connecting with the new
(reconnected) call.

Another potential use case could be explicitly turning video off through the returned options.

### Arguments

- `reconnectingCallId`: [`String`](https://developer.apple.com/documentation/swift/string) - The id of the old
  (reconnecting) call
- `reconnectingCallOptions`: [`ApplicationCallOptions`](./ApplicationCallOptions) - The options representing the state 
  the call was in when the reconnecting process started.

### Returns

- `N/A`

### Example

```swift
class ReconnectHandlerAdapter: ReconnectHandler {
    func onPrepareForReconnect(_ reconnectingCallId: String, _ reconnectingCallOptions: ApplicationCallOptions) -> ApplicationCallOptions {
        print("Preparing room call for reconnect, reconnecting call id is: \(reconnectingCallId)")

        // Add any custom data that will help you handle the reconnect flow on your backend application
        var options = reconnectingCallOptions
        var modifiedCustomData = options.customData
        modifiedCustomData["reconnectingCallId"] = reconnectingCallId
        options.customData = modifiedCustomData
        
        // Optionally turn off video
        options.video = false
        
        return options
    }
}
```
