- [`networkQuality: NetworkQuality`](#network-quality)
- [`currentMediaStats: CurrentMediaStats`](#current-media-stats)

\
\
<a name="network-quality"></a>

## `networkQuality`

### Description

Read-only [NetworkQuality](./NetworkQuality)  property representing the quality of local network.

### Example

```swift
extension CallController: NetworkQualityEventListener {
    func onNetworkQualityChanged(_ networkQualityChangedEvent: NetworkQualityChangedEvent) {
        let localNetworkQuality = networkQualityChangedEvent.networkQuality
        os_log("Local network quality changed to %s (%d)", localNetworkQuality.getName(), localNetworkQuality.getScore())
    }
}
```

\
\
<a name="current-media-stats"></a>

## `currentMediaStats`

### Description

Read-only [CurrentMediaStats](./CurrentMediaStats) property containing the summary of the current media stats of the
corresponding active call.

### Example

```swift
extension CallController: NetworkQualityEventListener {
    func onNetworkQualityChanged(_ networkQualityChangedEvent: NetworkQualityChangedEvent) {
        let currentMediaStats = networkQualityChangedEvent.currentMediaStats
        os_log("Current media stats are %@", currentMediaStats)
    }
}
```