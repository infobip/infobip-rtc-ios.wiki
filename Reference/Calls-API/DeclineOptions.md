- [`init(_ declineOnAllDevices: Bool)`](#init)
- [`declineOnAllDevices: Bool`](#decline-on-all-devices)

<a name="init"></a>

## `DeclineOptions(_ declineOnAllDevices)`

### Description

Creates an instance of the `DeclineOptions`.

### Arguments

- `declineOnAllDevices`: [`Bool`](./https://developer.apple.com/documentation/swift/bool) - if `false`, this call will only be rejected on the current device, while other devices receiving this call won't be affected and may still receive the call.

### Returns

- [`DeclineOptions`](./DeclineOptions.md) - Instance of the `DeclineOptions`.

### Example

```swift
let declineOptions = DeclineOptions(true)
```

<a name="decline-on-all-devices"></a>

## `declineOnAlldevices`

### Description

Getter for the `declineOnAllDevices` field.

### Returns

- [`Bool`](./https://developer.apple.com/documentation/swift/bool) - Value of the `declineOnAllDevices` field. `true` if the incoming call should be declined on all devices, otherwise `false`.

### Example

```swift
let declineOptions = DeclineOptions(true)
let isDeclinedOnAllDevices = declineOptions.declineOnAllDevices
```
