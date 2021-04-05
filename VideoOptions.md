* [`init(cameraOrientation: CameraOrientation)`](#init)
* [`cameraOrientation: CameraOrientation`](#cameraOrientation)
\
\
<a name="init"></a>
## `VideoOptions(cameraOrientation: CameraOrientation)`

### Description
Creates a new instance of `VideoOptions`.

### Arguments
* `cameraOrientation`: [`CameraOrientation`](./CameraOrientation)

### Returns
[`VideoOptions`](./VideoOptions) - instance of VideoOptions.

### Example
```
let videoOptions = VideoOptions(.front)
```
\
\
<a name="cameraOrientation"></a>
## `cameraOrientation: CameraOrientation`

### Description
Getter for `cameraOrientation` field.

### Arguments
none

### Returns
[`CameraOrientation`](./CameraOrientation) - value of `cameraOrientation` field.

### Example
```
let cameraOrientation = VideoOptions().cameraOrientation
```