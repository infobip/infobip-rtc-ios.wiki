- [`onNetworkQualityChanged(_ networkQualityChangedEvent: NetworkQualityChangedEvent)`](#on-network-quality-changed-event)
- [`onRemoteNetworkQualityChanged(_ networkQualityChangedEvent: NetworkQualityChangedEvent)`](#on-remote-network-quality-changed)

<a name="on-network-quality-changed-event"></a>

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

<a name="on-remote-network-quality-changed"></a>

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
