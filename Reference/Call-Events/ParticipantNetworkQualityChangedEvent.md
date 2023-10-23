- [`participant: Participant`](#participant)
- [`networkQuality: NetworkQuality`](#network-quality)

\
\
<a name="participant"></a>

## `participant`

### Description

Read-only [Participant](./Participant) property representing the participant whose network quality has changed.

### Example

```swift
extension CallController: ParticipantNetworkQualityEventListener {
    func onParticipantNetworkQualityChanged(_ participantNetworkQualityChangedEvent: ParticipantNetworkQualityChangedEvent) {
        let participant = participantNetworkQualityChangedEvent.participant
        os_log("%s's network quality changed.", participant)
    }
}
```

\
\
<a name="network-quality"></a>

## `networkQuality`

### Description

Read-only [NetworkQuality](./NetworkQuality) property representing the quality of the participant's network.

### Example

```swift
extension CallController: ParticipantNetworkQualityEventListener {
    func onParticipantNetworkQualityChanged(_ participantNetworkQualityChangedEvent: ParticipantNetworkQualityChangedEvent) {
        let participantNetworkQuality = participantNetworkQualityChangedEvent.networkQuality
        os_log("Participant network quality changed to %s (%d)", participantNetworkQuality.getName(), participantNetworkQuality.getScore())
    }
}
```