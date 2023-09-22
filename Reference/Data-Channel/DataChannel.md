- [`dataChannelEventListener: DataChannelEventListener?`](#data-channel-event-listener)
- [`send(text: String, _ completionHandler: @escaping (String?, ErrorCode?) -> Void))`](#send)
- [`send(text: String, to: Endpoint, _ completionHandler: @escaping (String?, ErrorCode?) -> Void))`](#send-to)

\
\
<a name="data-channel-event-listener"></a>
## `dataChannelEventListener`

### Description
Configures the event handler for data channel events.

### Example
```swift
let applicationCall = InfobipRTC.getActiveApplicationCall()
applicationCall.dataChannel()?.dataChannelEventListener = self
```

\
\
<a name="send"></a>

## `send(text, completionHandler)`

### Description

Sends data through the data channel to other call participants who have enabled the use of the data channel.

### Arguments

- `text`: [`String`](https://developer.apple.com/documentation/swift/string) - Data to be sent through the data channel.
- `completionHandler`: `(String?, ErrorCode?) -> Void` - Completion handler optionally receiving an ID of the sent text or 
  an [`ErrorCode`](./ErrorCode) in case the sending is unsuccessful.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveRoomCall() as? RoomCall {
    call.send(text: "Hello World!") { id, errorCode in
        if let errorCode = errorCode {
            print("An error has occurred: \(errorCode.description)")
        }
    }
}
```

\
\
<a name="send-to"></a>

## `send(text, to, completionHandler)`

### Description

Directly sends data through the data channel to a chosen endpoint participating in a call. This method ensures 
that the text is only sent to the chosen recipient and therefore is not received by other call participants.

### Arguments

- `text`: [`String`](https://developer.apple.com/documentation/swift/string) - Data to be sent through the data channel.
- `to`: [`Endpoint`](./Endpoint) - Endpoint to which data is to be sent directly. 
- `completionHandler`: `(String?, ErrorCode?) -> Void` - Completion handler optionally receiving an ID of the text which was 
  sent or an [`ErrorCode`](./ErrorCode) in case the sending is unsuccessful.

### Returns

- `N/A`

### Example

```swift
let infobipRTC: InfobipRTC = getInfobipRTCInstance()
if let call = infobipRTC.getActiveCall() as? WebrtcCall {
    call.send(text: "Hello", to: call.counterpart()) { id, errorCode in
        if let errorCode = errorCode {
            print("An error has occurred: \(errorCode.description)")
        }
    }
}
```