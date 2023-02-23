- [`onRinging(_ callRingingEvent: CallRingingEvent)`](#on-ringing)
- [`onEarlyMedia(_ callEarlyMediaEvent: CallEarlyMediaEvent)`](#on-early-media)
- [`onEstablished(_ callEstablishedEvent: CallEstablishedEvent)`](#on-established)
- [`onHangup(_ callHangupEvent: CallHangupEvent)`](#on-hangup)
- [`onError(_ errroEvent: ErrorEvent)`](#on-error)

\
\
<a name="on-ringing"></a>

## `onRinging(callRingingEvent)`

### Description

Method that is triggered when a call is ringing

### Arguments

- `callRingingEvent`: [`CallRingingEvent`](./CallRingingEvent) - Event instance which is used when a call is ringing.
Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-early-media"></a>

## `onEarlyMedia(callEarlyMediaEvent)`

### Description

Method that is triggered when there is media to be played before establishing a call.

### Arguments

- `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Event instance which is used when there is media
to be played before establishing a call. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-established"></a>

## `onEstablished(callEstablishedEvent)`

### Description

Method that is triggered when a call is established.

### Arguments

- `callEstablishedEvent`: [`CallEstablishedEvent`](./CallEstablishedEvent) - Event instance which is used when a call is
  established. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-hangup"></a>

## `onHangup(callHangupEvent)`

### Description

Method that is triggered when a call has been hung up. This covers both normal hang up and when a call has been hung up because of an error.

### Arguments

- `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Event instance which contains data relevant to the hangup.
Contains data about the hangup error code, which informs if the call ended without an error or with a certain error (depending on the code).

### Returns

- `N/A`

\
\
<a name="on-error"></a>

## `onError(errorEvent)`

### Description

Method that is triggered when a call has encountered an error which does not hang up the call.

### Arguments

- `errorEvent`: [`errorEvent`](./ErrorEvent) - Event instance which contains data relevant to the error.

### Returns

- `N/A`