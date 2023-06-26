- [`networkQuality: NetworkQuality`](#network-quality)
- [`currentMediaStats: CurrentMediaStats`](#current-media-stats)

\
\
<a name="network-quality"></a>

## `networkQuality`

### Description

Read-only [NetworkQuality](./NetworkQuality)  property representing the quality of local network.

\
\
<a name="current-media-stats"></a>

## `currentMediaStats`

### Description

Getter for the `currentMediaStats` field.

### Returns

- [`CurrentMediaStats`](./CurrentMediaStats) - Value of the `currentMediaStats` field that contains summary of the 
  current media stats of the corresponding active call. 

### Example

```swift
func onNetworkQualityChangedEvent(_ networkQualityChangedEvent: NetworkQualityChangedEvent) {
    os_log("Network quality has changed. Current media stats: %@", networkQualityChangedEvent.currentMediaStats)
}
```