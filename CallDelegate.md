* [`onRinging(_ callRingingEvent: CallRingingEvent)`](#onRinging)
* [`onEarlyMedia(_ callEarlyMediaEvent: CallEarlyMediaEvent)`](#onEarlyMedia)
* [`onEstablished(_ callEstablishedEvent: CallEstablishedEvent)`](#onEstablished)
* [`onUpdated(_ callUpdatedEvent: CallUpdatedEvent)`](#onUpdated)
* [`onHangup(_ callHangupEvent: CallHangupEvent)`](#onHangup)
* [`onError(_ callErrorEvent: CallErrorEvent)`](#onError)

<a name="onRinging"></a>

## `onRinging(_ callRingingEvent)`

### Description

Delegate function executed when an outgoing call starts ringing on the called device.

### Arguments

* `callRingingEvent`: [`CallRingingEvent`](./CallRingingEvent) - Instance of the `CallRingingEvent`.

### Returns

* `none`

### Example

```swift
func onRinging(_ callRingingEvent: CallRingingEvent) {
    os_log("Ringing...")
}
```

<a name="onEarlyMedia"></a>

## `onEarlyMedia(_ callEarlyMediaEvent)`

### Description

Delegate function executed when there is a ringback tone from the other side. It is triggered only when
the [`callPhoneNumber`](./InfobipRTC#callPhoneNumber) method is used.

### Arguments

* `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Instance of the `CallEarlyMediaEvent`.

### Returns

* `none`

### Example

```swift
func onEarlyMedia(_ callEarlyMediaEvent: CallEarlyMediaEvent) {
    os_log("Ringback tone received.")
}
```

<a name="onEstablished"></a>

## `onEstablished(_ callEstablishedEvent)`

### Description

Delegate function executed when call is established and media is ready to be exchanged.

### Arguments

* `callEstablishedEvent`: [`CallEstablishedEvent`](./CallEstablishedEvent) - Instance of the `CallEstablishedEvent`.

### Returns

* `none`

### Example

```swift
func onEstablished(_ callEstablishedEvent: CallEstablishedEvent) {
    os_log("Call established.")
}
```

<a name="onUpdated"></a>

## `onUpdated(_ callUpdatedEvent)`

### Description

Delegate function executed when some changes occurred during the call (e.g. user toggled video or screen share).

### Arguments

* `callUpdatedEvent`: [`CallUpdatedEvent`](.CallUpdatedEvent) - Instance of the `CallUpdatedEvent`.

### Returns

* `none`

### Example

```swift
func onUpdated(_ callUpdatedEvent: CallUpdatedEvent) {
    os_log("Call updated.")
}
```

<a name="onHangup"></a>

## `onHangup(_ callHangupEvent)`

### Description

Delegate function executed when call is hung up.

### Arguments

* `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Instance of the `CallHangupEvent`.

### Returns

* `none`

### Example

```swift
func onHangup(_ callHangupEvent: CallHangupEvent) {
    os_log("Call finished. Status: %s", callHangupEvent.errorCode.name)
}
```

<a name="onError"></a>

## `onError(_ callErrorEvent)`

### Description

Delegate function executed when call is ended due to error.

### Arguments

* `callErrorEvent`: [`CallErrorEvent`](./CallErrorEvent) - Instance of the `CallErrorEvent`.

### Returns

* `none`

### Example

```swift
func onError(_ callErrorEvent: CallErrorEvent) {
    os_log("Call ended, reason: %s", callErrorEvent.reason.description)
}
```

