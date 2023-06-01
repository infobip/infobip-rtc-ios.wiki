- [`init(_ cameraOrientation: CameraOrientation, _ videoMode: VideoMode)`](#init)
- [`cameraOrientation: CameraOrientation`](#camera-orientation)
- [`videoMode: VideoMode`](#video-mode)

\
\
<a name="init"></a>

## `VideoOptions(cameraOrientation)`

### Description

Creates an instance of the `VideoOptions`.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Optional enum value representing camera facing mode
  for local video. Default value is `front`.
- `videoMode`: [`VideoMode`](./VideoMode) - Optional enum value representing video mode of the call. Default value is 
  `presentation`.

### Returns

- [`VideoOptions`](./VideoOptions) - Instance of the `VideoOptions`.

### Example

```swift
let videoOptions = VideoOptions(CameraOrientation.front, VideoMode.presentation)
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