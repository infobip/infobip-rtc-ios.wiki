# `extends` [`Error`](https://developer.apple.com/documentation/swift/error)

- [`message: String`](#message)

\
\
<a name="message"></a>

## `message`

### Description

Read-only property representing the error message describing the reason for the errors that occur during video filter
operation.

### Example

```swift
let videoFilterErrorEventListener = { error in
    print("Error occurred: \(error.message)")
}
```
