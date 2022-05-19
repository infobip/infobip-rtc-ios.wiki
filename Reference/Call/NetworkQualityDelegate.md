- [`onNetworkQualityChanged(_ networkQualityChangedEvent: NetworkQualityChangedEvent)`](#onNetworkQualityChangedEvent)
- [`onRemoteNetworkQualityChanged(_ networkQualityChangedEvent: NetworkQualityChangedEvent)`](#onNetworkQualityChangedEvent)

<a name="onNetworkQualityChangedEvent"></a>

## `onNetworkQualityChangedEvent(_ networkQualityChangedEvent)`

### Description

Delegate function executed when the local network quality changes.

### Arguments

- `networkQualityChangedEvent`: [`NetworkQualityChangedEvent`](./NetworkQualityChangedEvent) - Instance of
  the `NetworkQualityChangedEvent`.

### Returns

- `none`

### Example

```swift
func onNetworkQualityChanged(_ networkQualityChangedEvent: NetworkQualityChangedEvent) {
  let localNetworkQuality = networkQualityChangedEvent.networkQuality
  os_log("Local network quality changed: %s (%d)", localNetworkQuality.getName(), localNetworkQuality.getScore())
}
```

<a name="onRemoteNetworkQualityChanged"></a>

## `onRemoteNetworkQualityChanged(networkQualityChanged)`

### Description

Delegate function executed when the remote network quality changes.

### Arguments

- `networkQualityChangedEvent`: [`NetworkQualityChangedEvent`](./NetworkQualityChangedEvent) - Instance of
  the `NetworkQualityChangedEvent`.

### Returns

- `none`

### Example

```swift
func onRemoteNetworkQualityChanged(_ networkQualityChangedEvent: NetworkQualityChangedEvent) {
  let remoteNetworkQuality = networkQualityChangedEvent.networkQuality
  os_log("Remote network quality changed: %s (%d)", remoteNetworkQuality.getName(), remoteNetworkQuality.getScore())
}
```
