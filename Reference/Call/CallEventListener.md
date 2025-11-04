- [`onRinging(_ callRingingEvent: CallRingingEvent)`](#on-ringing)
- [`onEarlyMedia(_ callEarlyMediaEvent: CallEarlyMediaEvent)`](#on-early-media)
- [`onEstablished(_ callEstablishedEvent: CallEstablishedEvent)`](#on-established)
- [`onHangup(_ callHangupEvent: CallHangupEvent)`](#on-hangup)
- [`onError(_ errorEvent: ErrorEvent)`](#on-error)
- [`onReconnecting(_ callReconnectingEvent: CallReconnectingEvent)`](#on-reconnecting)
- [`onReconnected(_ callReconnectedEvent: CallReconnectedEvent)`](#on-reconnected)
- [`onCallRecordingStarted(_ callRecordingStartedEvent: CallRecordingStartedEvent)`](#on-call-recording-started)
- [`onTalkingWhileMuted(_ talkingWhileMutedEvent: TalkingWhileMutedEvent)`](#on-talking-while-muted)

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

- `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Event instance which is used when there is
  media to be played before establishing a call. Does not contain any additional data.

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

Method that is triggered when a call has been hung up. This covers both normal hang up and when a call has been hung up
because of an error.

### Arguments

- `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Event instance which contains data relevant to the hangup.
  Contains data about the hangup error code, which informs if the call ended without an error or with a certain error (
  depending on the code).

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

\
\
<a name="on-reconnecting"></a>

## `onReconnecting(callReconnectingEvent)`

### Description

Method that is triggered when the call initiates the reconnecting process.

### Arguments

- `callReconnectingEvent`: [`CallReconnectingEvent`](./CallReconnectingEvent) - Event instance which is used when the
  call initiates the reconnecting process. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-reconnected"></a>

## `onReconnected(callReconnectedEvent)`

### Description

Method that is triggered when the call has been successfully reconnected.

### Arguments

- `callReconnectedEvent`: [`CallReconnectedEvent`](./CallReconnectedEvent) - Event instance which is used when the call
  has been reconnected. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-call-recording-started"></a>

## `onCallRecordingStarted(callRecordingStartedEvent)`

### Description

Method that is triggered when the call recording has been started.

### Arguments

- `callRecordingStartedEvent`: [`CallRecordingStartedEvent`](./CallRecordingStartedEvent) - Event instance which
  contains data about the current recording type in the call when the call recording is started.

### Returns

- `N/A`

\
\
<a name="on-talking-while-muted"></a>

## `onTalkingWhileMuted(talkingWhileMutedEvent)`

### Description

Method that is triggered when a local participant starts talking while muted.

### Arguments

- `talkingWhileMutedEvent`: [`TalkingWhileMutedEvent`](./TalkingWhileMutedEvent) - Event instance which is used when local
  participant starts talking while muted. Does not contain any additional data.

### Returns

- `N/A`
