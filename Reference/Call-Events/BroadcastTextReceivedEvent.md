- [`text: String`](#text)
- [`date: Date`](#date)

\
\
<a name="text"></a>

## `text`

### Description

Read-only property that represents the content of the text.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Represents the textual content of the text
  for which the event has been received.

### Example

```swift
func onBroadcastTextReceived(_ broadcastTextReceivedEvent: BroadcastTextReceivedEvent) {
    os_log("The received broadcasted text is %@.", broadcastTextReceivedEvent.text)
}
```

\
\
<a name="date"></a>

## `date`

### Description

Read-only property that represents the `date` when the text was received.

### Returns

- [`Date`](https://developer.apple.com/documentation/foundation/date) - Represents the date and time when the text was received.

### Example

```swift
func onBroadcastTextReceived(_ broadcastTextReceivedEvent: BroadcastTextReceivedEvent) {
    os_log("The time of receiving the text is %@.", broadcastTextReceivedEvent.date)
}
```
