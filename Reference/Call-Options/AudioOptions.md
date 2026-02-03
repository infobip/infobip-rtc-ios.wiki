- [`init(_ audioQualityMode: AudioQualityMode, _ detectTalkingWhileMuted: Bool)`](#init)
- [`audioQualityMode: AudioQualityMode`](#audio-quality-mode)
- [`detectTalkingWhileMuted: Bool`](#detect-talking-while-muted)

\
\
<a name="init"></a>

## `init(audioQualityMode, detectTalkingWhileMuted)`

### Description

Creates an instance of the `AudioOptions`.

### Arguments

- `audioQualityMode`: [`AudioQualityMode`](./AudioQualityMode) - Optional enum value representing the audio quality
  mode. Default value is `auto`.
- `detectTalkingWhileMuted`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Optional boolean value
  representing whether microphone activity will be monitored while muted in order to detect talking. Default value is
  `false`.

### Returns

- [`AudioOptions`](./AudioOptions) - Instance of the `AudioOptions`.

### Example

```swift
let audioOptions = AudioOptions(.lowData, true)
```

\
\
<a name="audio-quality-mode"></a>

## `audioQualityMode`

### Description

Getter for the `audioQualityMode` field.

### Arguments

- `none`

### Returns

- [`AudioQualityMode`](./AudioQualityMode) - Enum value of the `audioQualityMode` field that represents how data
  consumption affects audio quality.

### Example

```swift
let audioQualityMode = audioOptions.audioQualityMode
```

\
\
<a name="detect-talking-while-muted"></a>

## `detectTalkingWhileMuted`

### Description

Getter for the `detectTalkingWhileMuted` field.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `detectTalkingWhileMuted` field that
  represents whether microphone activity will be monitored while muted in order to detect talking.

### Example

```swift
let detectTalkingWhileMuted = audioOptions.detectTalkingWhileMuted
```
