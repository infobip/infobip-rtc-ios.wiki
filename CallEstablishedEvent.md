* [`localVideoTrack: VideoTrack?`](#localVideoTrack)
* [`remoteVideoTrack: VideoTrack?`](#remoteVideoTrack)

<a name="localVideoTrack"></a>

## `localVideoTrack`

### Description

Getter for the `localVideoTrack` field.

### Returns

* `VideoTrack?`: [`VideoTrack`](./VideoTrack) - Value of the `localVideoTrack` field representing local video
  stream. `nil` if there is no local video.

### Example

```swift
func onEstablished(_ callEstablishedEvent: CallEstablishedEvent) {
    let localVideoTrack = callEstablishedEvent.localVideoTrack
    if localVideoTrack != nil {
      if let localView = self.localView {
        localVideoTrack!.addRenderer(localView)
      }
    }
}
```

<a name="remoteRTCVideoTrack"></a>

## `remoteVideoTrack`

### Description

Getter for the `remoteVideoTrack` field.

### Returns

* `VideoTrack?`: [`VideoTrack`](./VideoTrack) - Value of the `remoteVideoTrack` field representing remote video
  stream. `nil` if there is no remote video.

### Example

```swift
func onEstablished(_ callEstablishedEvent: CallEstablishedEvent) {
    let remoteVideoTrack = callEstablishedEvent.remoteVideoTrack
    if remoteVideoTrack != nil {
      if let remoteView = self.remoteView {
        remoteVideoTrack!.addRenderer(remoteView)
      }
    }
}
```
