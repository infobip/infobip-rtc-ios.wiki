- [`text: String`](#text)
- [`from: Endpoint`](#from)
- [`isDirect: Bool`](#is-direct)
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
func onTextReceived(_ textReceivedEvent: TextReceivedEvent) {
    os_log("The received text is %@.", textReceivedEvent.text)
}
```

\
\
<a name="from"></a>

## `from`

### Description

Read-only property that represents the sender's endpoint.

### Returns

- [`Endpoint`](./Endpoint) - Represents the endpoint from which the received text was sent.

### Example

```swift
func onTextReceived(_ textReceivedEvent: TextReceivedEvent) {
    os_log("The text has been sent by %@.", textReceivedEvent.from.identifier())
}
```

\
\
<a name="is-direct"></a>

## `isDirect`

### Description

Read-only property that represents the `isDirect` status of the text.

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents whether the received text has 
  been sent directly to its recipient. 

### Example

```swift
func onTextReceived(_ textReceivedEvent: TextReceivedEvent) {
  if (textReceivedEvent.isDirect) {
    os_log("The received text has been sent directly.")
  } 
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
func onTextReceived(_ textReceivedEvent: TextReceivedEvent) {
    os_log("The time of receiving the text is %@.", textReceivedEvent.date)
}
```
