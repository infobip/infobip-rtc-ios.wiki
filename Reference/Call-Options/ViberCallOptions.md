## `extends` [`CallOptions`](./CallOptions)

- [`init(audio: Bool = true, audioOptions: AudioOptions = AudioOptions()`](#init)

\
\
<a name="init"></a>

## `ViberCallOptions(audio, audioOptions)`

### Description

Creates an instance of `ViberCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.apple.com/documentation/swift/bool) - Flag indicating whether the local audio
  should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.

### Returns

- [`ViberCallOptions`](./ViberCallOptions) - Instance of the `ViberCallOptions`.

### Example

```swift
let viberCallOptions = ViberCallOptions(audio: true)
```
