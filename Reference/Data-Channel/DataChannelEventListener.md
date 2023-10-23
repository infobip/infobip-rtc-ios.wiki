- [`onTextDelivered(_ textDeliveredEvent: TextDeliveredEvent)`](#on-text-delivered-event)
- [`onTextReceived(_ textReceivedEvent: TextReceivedEvent)`](#on-text-received-event)
- [`onBroadcastTextReceived(_ broadcastTextReceivedEvent: BroadcastTextReceivedEvent)`](#on-broadcast-text-received-event)

\
\
<a name="on-text-delivered-event"></a>

## `onTextDelivered(textDeliveredEvent)`

### Description

Method that is triggered when the previously sent text has been (un)successfully delivered.

### Arguments

- `textDeliveredEvent`: [`TextDeliveredEvent`](./TextDeliveredEvent) - Event instance containing additional information
  about the delivered text.

### Returns

- `N/A`

\
\
<a name="on-text-received-event"></a>

## `onTextReceived(textReceivedEvent)`

### Description

Method that is triggered when the new text has been received.

### Arguments

- `textReceivedEvent`: [`TextReceivedEvent`](./TextReceivedEvent) - Event instance containing additional information 
  about the received text.

### Returns

- `N/A`

\
\
<a name="on-broadcast-text-received-event"></a>

## `onBroadcastTextReceived(broadcastTextReceivedEvent)`

### Description

Method that is triggered when the new broadcasted text has been received.

### Arguments

- `broadcastTextReceivedEvent`: [`BroadcastTextReceivedEvent`](./BroadcastTextReceivedEvent) - Event instance containing additional information 
  about the received text.

### Returns

- `N/A`
