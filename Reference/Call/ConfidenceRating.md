```
typealias ConfidenceRating = [String: Double]
```

Defined as a [`dictionary`](https://developer.apple.com/documentation/swift/dictionary) in which the keys are detection
class names of type [`String`](https://developer.apple.com/documentation/swift/string) and values are confidence scores
of type [`Double`](https://developer.apple.com/documentation/swift/double).

Detection classes include: `HUMAN`, `MACHINE`, `NOISE`, `SILENCE`, `RINGING`, `MUSIC`, and `OTHER`.

### Example

```swift
let confidenceRating: ConfidenceRating = [
    "HUMAN": 0.85,
    "MACHINE": 0.05,
    "NOISE": 0.03,
    "SILENCE": 0.02,
    "RINGING": 0.02,
    "MUSIC": 0.02,
    "OTHER": 0.01
]
```
