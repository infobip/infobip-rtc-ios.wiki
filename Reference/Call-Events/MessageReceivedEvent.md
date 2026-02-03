- [`message: String`](#message)

\
\
<a name="message"></a>

## `message`

### Description

Read-only property that represents the content of the message.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Represents the textual content of the message
  for which the event has been received.

### Example

```swift
func onMessageReceived(_ messageReceivedEvent: MessageReceivedEvent) {
    os_log("The received message is %@.", messageReceivedEvent.message)
}
```