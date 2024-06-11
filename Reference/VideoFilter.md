> **Note**: Your video filter implementation needs to implement this protocol.
> For example implementations that fit common use cases, take a look at
> our [`RTC extensions library`](https://github.com/infobip/infobip-rtc-extensions-ios).

- [`start(_ resolution: CGSize, _ sourceFps: Int, _ videoFilterManager: VideoFilterManager) throws`](#start)
- [`applyFilter(_ ciImage: CIImage, _ rotation: Int, _ timeStampNs: Int, _ completion: @escaping (_ ciImage: CIImage) -> Void) throws`](#apply-filter)
- [`stop()`](#stop)

\
\
<a name="start"></a>

## `start(resolution, sourceFps, videoFilterManager)`

### Description

Initialize the video filter with the specified parameters and prepare to process video frames.

### Arguments

- `resolution`: [`CGSize`](https://developer.apple.com/documentation/corefoundation/cgsize) - A structure that contains
  width and height values of the source camera stream.
- `sourceFps`: [`Int`](https://developer.apple.com/documentation/swift/int) - The framerate of the source camera stream.
- `videoFilterManager`: [`VideoFilterManager`](./VideoFilterManager) - The video filter manager currently using this
  video filter.

### Returns

- `N/A`

\
\
<a name="apply-filter"></a>

## `applyFilter(ciImage, rotation, timeStampNs, completion)`

### Description

Called once per frame. This should execute the filter logic and generate a new frame containing the filtered frame to
use as video output. Once the filtered frame is ready, the video filter should be notified through completion handler.
The supplied frame is encoded and sent as video output.

### Arguments

- `ciImage`: [`CIImage?`](https://developer.apple.com/documentation/coreimage/ciimage) - The raw image that the
  filtering logic should be performed on.
- `rotation`: [`Int`](https://developer.apple.com/documentation/swift/int) - The rotation of the frame. Useful if your
  filtering logic needs to know whether the video isn't upright (e.g. device is upside down).
- `timeStampNs`: [`Int`](https://developer.apple.com/documentation/swift/int) - Timestamp of the frame in nanoseconds.
- `completion`: `(ciImage: CIImage) -> Void` - The completion which should be called to supply a filtered image. The
  supplied [`CIImage`](https://developer.apple.com/documentation/coreimage/ciimage) is then encoded and sent as video
  output.

### Returns

- `N/A`

\
\
<a name="stop"></a>

## `stop()`

### Description

Stop the video filter. All associated resources should be deallocated as the video filter may not be started again and
the instance could be discarded. A stopped filter may be started again, using the `start` method. This method is
guaranteed to be called exactly once after each invocation of `start`, including if the initialization fails.

### Arguments

- `none`

### Returns

- `N/A`
