- [`init(_ cameraOrientation: CameraOrientation)`](#init)
- [`cameraOrientation: CameraOrientation`](#cameraOrientation)

<a name="init"></a>

## `VideoOptions(_ cameraOrientation)`

### Description

Creates an instance of the `VideoOptions`.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Optional enum value representing camera facing mode
  for local video. Default value is `front`.

### Returns

- [`VideoOptions`](./VideoOptions) - Instance of the `VideoOptions`.

### Example

```swift
let videoOptions = VideoOptions(CameraOrientation.front)
```

<a name="cameraOrientation"></a>

## `cameraOrientation`

### Description

Getter for the `cameraOrientation` field.

### Returns

- [`CameraOrientation`](./CameraOrientation) - Value of the `cameraOrientation` field representing camera facing mode.

### Example

```swift
let cameraOrientation = VideoOptions().cameraOrientation
```
