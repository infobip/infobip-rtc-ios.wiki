- [`init(_ cameraOrientation: CameraOrientation, _ videoMode: VideoMode, _ cameraVideoFrameRate: Int, _ screenShareFrameRate: Int, _ videoFilter: VideoFilter?)`](#init)
- [`cameraOrientation: CameraOrientation`](#camera-orientation)
- [`videoMode: VideoMode`](#video-mode)
- [`cameraVideoFrameRate: Int`](#camera-video-frame-rate)
- [`screenShareFrameRate: Int`](#screen-share-frame-rate)
- [`videoFilter: VideoFilter?`](#video-filter)

\
\
<a name="init"></a>

## `init(cameraOrientation, videoMode, cameraVideoFrameRate, screenShareFrameRate, videoFilter)`

### Description

Creates an instance of the `VideoOptions`.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Optional enum value representing camera facing mode
  for local video. Default value is [`.front`](./CameraOrientation#front).
- `videoMode`: [`VideoMode`](./VideoMode) - Optional enum value representing video mode of the call. Default value is
  [`.presentation`](./VideoMode#presentation).
- `cameraVideoFrameRate`: [`Int`](https://developer.apple.com/documentation/swift/int) - Optional value representing
  the camera video frame rate. Default is `24`.
- `screenShareFrameRate`: [`Int`](https://developer.apple.com/documentation/swift/int) - Optional value representing
  the screen share frame rate. Default is `8`.
- `videoFilter`: [`VideoFilter?`](./VideoFilter) - Optional object that represents the video filter to be applied on the
  camera video stream. Default value is `nil`.

### Returns

- [`VideoOptions`](./VideoOptions) - Instance of the `VideoOptions`.

### Example

```swift
let videoOptions = VideoOptions(.front, .presentation, 30, 8, nil)
```

\
\
<a name="camera-orientation"></a>

## `cameraOrientation`

### Description

Writable property representing the [camera facing mode](./CameraOrientation).

### Example

```swift
let cameraOrientation = VideoOptions().cameraOrientation
```

\
\
<a name="video-mode"></a>

## `videoMode`

### Description

Writable property representing the [video mode](./VideoMode) of the call.

### Returns

- [`VideoMode`](./VideoMode) - Value of the `videoMode` field.

### Example

```swift
let videoMode = VideoOptions().videoMode
```

\
\
<a name="camera-video-frame-rate"></a>

## `cameraVideoFrameRate`

### Description

Writable property representing frame rate of the camera video.

### Returns

- [`Int`](https://developer.apple.com/documentation/swift/int) - Value of the `cameraVideoFrameRate` field representing
  frame rate of the camera video. The value ranges from 1 to 30 frames per second (fps).

### Example

```swift
let cameraVideoFrameRate = VideoOptions().cameraVideoFrameRate
```

\
\
<a name="screen-share-frame-rate"></a>

## `screenShareFrameRate`

### Description

Writable property representing frame rate of the screen share video.

### Returns

- [`Int`](https://developer.apple.com/documentation/swift/int) - Value of the `screenShareFrameRate` field representing
  frame rate of the screen share video. The value ranges from 1 to 30 frames per second (fps).

### Example

```swift
let screenShareFrameRate = VideoOptions().screenShareFrameRate
```

\
\
<a name="video-filter"></a>

## `videoFilter`

### Description

Writable property representing the [video filter](./VideoFilter) that should be applied on the camera video stream.

### Returns

- [`VideoFilter?`](./VideoFilter) - Value of the `videoFilter` field.

### Example

```swift
let videoFilter = VideoOptions().videoFilter
```