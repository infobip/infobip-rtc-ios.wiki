- [`init(mode: ScreenShareMode = .inApp, appGroup: String? = nil)`](#init)
- [`mode: ScreenShareMode`](#mode)
- [`appGroup: String?`](#app-group)

\
\
<a name="init"></a>

## `init(mode, appGroup)`

### Description

Creates an instance of the `ScreenShareOptions`.

### Arguments

- `mode`: [`ScreenShareMode`](./ScreenShareMode) - Optional enum value representing the screen share mode. Default value
  is [`.inApp`](./ScreenShareMode#in-app).
- `appGroup`: [`String?`](https://developer.apple.com/documentation/swift/string) - Optional App Group identifier
  required for broadcast screen sharing. This must match the App Group configured in both your main app and broadcast
  extension. Default value is `nil`. Required when `mode` is `.broadcast`.

### Returns

- [`ScreenShareOptions`](./ScreenShareOptions) - Instance of the `ScreenShareOptions`.

### Example

```swift
// For in-app screen share (captures only your app)
let inAppOptions = ScreenShareOptions()

// For broadcast screen share (captures entire device screen)
let broadcastOptions = ScreenShareOptions(mode: .broadcast, appGroup: "group.com.yourcompany.yourapp")
```

\
\
<a name="mode"></a>

## `mode`

### Description

Read-only property representing the [screen share mode](./ScreenShareMode).

### Returns

- [`ScreenShareMode`](./ScreenShareMode) - Value of the `mode` field.

### Example

```swift
let options = ScreenShareOptions()
let mode = options.mode
```

\
\
<a name="app-group"></a>

## `appGroup`

### Description

Read-only property representing the App Group identifier used for broadcast screen sharing. This identifier enables
communication between your main app and the broadcast extension through shared memory.

### Returns

- [`String?`](https://developer.apple.com/documentation/swift/string) - Value of the `appGroup` field. `nil` for in-app
  screen share mode.

### Example

```swift
let options = ScreenShareOptions(mode: .broadcast, appGroup: "group.com.yourcompany.yourapp")
let appGroup = options.appGroup
```
