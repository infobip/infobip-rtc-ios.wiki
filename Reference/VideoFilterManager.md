The video filter manager, mainly used to emit video filter specific errors that do not occur synchronously, and to
perform operations on the dedicated video filter
[`DispatchQueue`](https://developer.apple.com/documentation/dispatch/dispatchqueue).

- [`videoFilter: VideoFilter`](#video-filter)
- [`filterQueue: DispatchQueue`](#filter-queue)
- [`notifyError(_ videoFilterError: VideoFilterError)`](#notify-error)
- [`configureFramerate(_ filterFps: Int)`](#configure-framerate)

\
\
<a name="video-filter"></a>

## `videoFilter`

### Description

Read-only property representing the inner [`VideoFilter`](./VideoFilter) performing the filtering logic.

### Returns

- [`VideoFilter`](./VideoFilter) - The currently managed video filter.

\
\
<a name="filter-queue"></a>

## `filterQueue`

### Description

Read-only property representing the video filter
[`DispatchQueue`](https://developer.apple.com/documentation/dispatch/dispatchqueue). Use this reference for operations
that must be performed on the same queue as video filtering (e.g. changing your video filter options). Only valid
while the video filter is running (i.e. after `start` and before `stop` have been invoked).

### Returns

- [`DispatchQueue`](https://developer.apple.com/documentation/dispatch/dispatchqueue) - A reference to the dispatch queue
  responsible for performing video filter specific operations.

\
\
<a name="notify-error"></a>

## `notifyError(videoFilterError)`

### Description

If the video filter encounters an unrecoverable error which wasn't thrown synchronously during initialization, it should
be reported through this method. Once called, the video filter will be stopped and removed, falling back to the
unfiltered video stream.

### Returns

- `N/A`

\
\
<a name="configure-framerate"></a>

## `configureFramerate(filterFps)`

### Description

Configure what framerate the video filter should request filtered frames with. Doesn't affect
the source framerate. The effective framerate is `min(sourceFramerate, filterFramerate)`.
If the filter is configured to operate at a lower framerate than the source, frameskipping
will occur. For example, if the source feed is 30 fps, while the video filter is configured to operate
at 15 fps, every second frame will be skipped to avoid hiccups while still meeting the requirements.

### Returns

- `N/A`
