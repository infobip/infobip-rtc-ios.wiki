* [`init(audio: Bool, video: Bool)`](#init)
* [`audio: Bool`](#audio)
* [`video: Bool`](#video)
\
\
<a name="init"></a>
## `RecordingOptions(audio: Bool video: Bool)`

### Description
Creates a new instance of `RecordingOptions`.

### Arguments
* `audio` : [`Bool`](https://developer.apple.com/documentation/swift/bool) - true if audio should be recorded. Default false.
* `video` : [`Bool`](https://developer.apple.com/documentation/swift/bool) - true if video should be recorded. Default false.

### Returns
[`RecordingOptions`](./RecordingOptions) - new RecordingOptions instance.

### Example
```

let recordingOptions = RecordingOptions(true, true) // Both audio and video stream will be recorded.
```
\
\
<a name="audio"></a>
## `audio: Bool`

### Description
Returns true if audio stream is being recorded, else false.

### Arguments
none

### Returns
[`Bool`](https://developer.apple.com/documentation/swift/bool) - true if audio stream is recorded, else false.

### Example
```
let call = InfobipRTC.getActiveCall()
let recordingOptions = call.getRecordingOptions()
os_log("Audio stream is being recorded: %@", recordingOptions.audio)
```
\
\
<a name="video"></a>
## `video: Bool`

### Description
Returns true if video stream is being recorded, else false.

### Arguments
none

### Returns
[`Bool`](https://developer.apple.com/documentation/swift/bool) - true if video stream is recorded, else false.

### Example
```
let call = InfobipRTC.getActiveCall()
let recordingOptions = call.getRecordingOptions()
os_log("Video stream is being recorded: %@", recordingOptions.video)
```