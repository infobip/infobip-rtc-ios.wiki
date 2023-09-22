- [`id: String`](#id)
- [`delivered: Bool`](#delivered)
- [`date: Date`](#date)

\
\
<a name="id"></a>

## `id`

### Description

Read-only property that represents the `id` of the text.

### Returns

- [`String`](https://developer.apple.com/documentation/swift/string) - Represents the id of the text for which the 
  event has been received.

### Example

```swift
func onTextDelivered(_ textDeliveredEvent: TextDeliveredEvent) {
    os_log("The id of the text is %@.", textDeliveredEvent.id)
}
```

\
\
<a name="delivered"></a>

## `delivered`

### Description

Read-only property that represents the `delivered` status of the text.

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Represents the delivery status of the 
  text for which the event has been received. If `true`, the text has been delivered successfully. 

### Example

```swift
func onTextDelivered(_ textDeliveredEvent: TextDeliveredEvent) {
  if (textDeliveredEvent.delivered) {
    os_log("The text has been delivered successfully.")
  } 
}
```

\
\
<a name="date"></a>

## `date`

### Description

Read-only property that represents the `date` of the (un)successful delivery of the text.

### Returns

- [`Date`](https://developer.apple.com/documentation/foundation/date) - Represents the date and time of the
  (un)successful delivery of the text.

### Example

```swift
func onTextDelivered(_ textDeliveredEvent: TextDeliveredEvent) {
    os_log("The delivery time is %@.", textDeliveredEvent.date)
}
```