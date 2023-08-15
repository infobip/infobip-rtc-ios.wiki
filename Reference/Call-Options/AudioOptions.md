- [`init(_ lowDataMode: Bool`](#init)
- [`lowDataMode: Bool`](#low-data-mode)

\
\
<a name="init"></a>

## `AudioOptions(lowDataMode)`

### Description

Creates an instance of the `AudioOptions`.

### Arguments

- `lowDataMode`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Bool value representing whether low data mode is enabled, `false` by default. 

### Returns

- [`AudioOptions`](./AudioOptions) - Instance of the `AudioOptions`.

### Example

```swift
let audioOptions = AudioOptions(true)
```

\
\
<a name="low-data-mode"></a>

## `lowDataMode`

### Description

Getter for the `lowDataMode` field.

### Arguments

- `none`

### Returns

- [`Bool`](https://developer.apple.com/documentation/swift/bool) - Value of the `lowDataMode` field indicating whether the
  low data mode is enabled or not. If low data mode is enabled, audio quality will be poorer, as less data will be consumed.

### Example

```swift
let isLowDataModeEnabled = AudioOptions().lowDataMode
```

