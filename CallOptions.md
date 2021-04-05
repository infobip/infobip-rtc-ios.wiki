* [`init(video: Bool, videoOptions: VideoOptions, recordingOptions: RecordingOptions, customData: [String: String])`](#init)
* [`video: Bool`](#video)
* [`videoOptions: VideoOptions`](#videoOptions)
* [`recordingOptions: RecordingOptions`](#recordingOptions)
* [`customData: [String: String]`](#customData)
\
\
<a name="init"></a>
#### `CallOptions(video: Bool, videoOptions: VideoOptions, recordingOptions: RecordingOptions, customData: [String: String])`

### Description
Creates a new instance of `CallOptions`.

### Arguments
* `video`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - true if local video should be sent, else false. Default false.
* `videoOptions`: [`VideoOptions`](./VideoOptions) - video options to be used when making a call. If not defined, default video options will be used.
* `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - recording options to be used when making a call. If not defined, default recording option will be used.
* `customData`: [`[String: String]`](https://developer.apple.com/documentation/swift/dictionary) - dictionary containing custom data to be sent to destination. Default empty dictionary.

### Returns
[`CallOptions`](./CallOptions) - instance of CallOptions.

### Example
```
let customData = ["userId": "bgxy-as45-ddf3"]
let callOptions = CallOptions(video: true, VideoOptions(.back), recordingOptions: RecordingOptions(true, false), customData)
```
\
\
<a name="video"></a>
## `video: Bool`

### Description
Getter for `video` field.

### Arguments
none

### Returns
* `video`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - value of `video` field.

### Example
```
let video = CallOptions().video;
```
\
\
<a name="videoOptions"></a>
## `videoOptions: VideoOptions`

### Description
Getter for `videoOptions` field.

### Arguments
none

### Returns
[`VideoOptions`](./VideoOptions) - value of `videoOptions` field.

### Example
```
let videoOptions = CalllOptions().videoOptions
```
\
\
<a name="recordingOptions"></a>
## `recordingOptions: RecordingOptions`

### Description
Getter for `recordingOptions` field.

### Arguments
none

### Returns
[`RecordingOptions`](./RecordingOptions) - value of `recordingOptions` field.

### Example
```
let recordingOptions = CallOptions().recordingOptions
```
\
\
<a name="customData"></a>
## `customData: [String: String]`

### Description
Getter for `customData` field.

### Arguments
none

### Returns
[`[String: String]`](https://developer.apple.com/documentation/swift/dictionary) - value of `customData` field.

### Example
```
let customData = CallOptions().customData
```