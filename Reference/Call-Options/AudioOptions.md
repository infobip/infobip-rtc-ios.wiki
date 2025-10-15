- [`init(_ audioQualityMode: AudioQualityMode)`](#init)
- [`audioQualityMode: AudioQualityMode`](#audio-quality-mode)

\
\
<a name="init"></a>

## `init(audioQualityMode)`

### Description

Creates an instance of the `AudioOptions`.

### Arguments

- `audioQualityMode`: [`AudioQualityMode`](./AudioQualityMode) - Optional enum value representing the audio quality
  mode. Default value is `auto`.

### Returns

- [`AudioOptions`](./AudioOptions) - Instance of the `AudioOptions`.

### Example

```swift
let audioOptions = AudioOptions(.lowData)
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
let audioQualityMode = AudioOptions().audioQualityMode
```

