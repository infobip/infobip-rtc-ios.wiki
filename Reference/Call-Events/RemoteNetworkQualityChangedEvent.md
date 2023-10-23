- [`networkQuality: NetworkQuality`](#network-quality)

\
\
<a name="network-quality"></a>

## `networkQuality`

### Description

Read-only [NetworkQuality](./NetworkQuality) property representing the quality of remote participant's network.

### Example

```swift
extension CallController: RemoteNetworkQualityEventListener {
    func onRemoteNetworkQualityChanged(_ remoteNetworkQualityChangedEvent: RemoteNetworkQualityChangedEvent) {
        let remoteNetworkQuality = remoteNetworkQualityChangedEvent.networkQuality
        os_log("Remote network quality changed to %s (%d)", remoteNetworkQuality.getName(), remoteNetworkQuality.getScore())
    }
}
```