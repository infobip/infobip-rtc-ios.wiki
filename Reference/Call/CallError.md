- [`invalidToken`](#invalidToken)
- [`expiredToken`](#expiredToken)
- [`noInternetConnection`](#noInternetConnection)
- [`invalidDestination`](#invalidDestination)
- [`invalidCustomData`](#invalidCustomData)
- [`callInProgress`](#callInProgress)
- [`missingMicrophonePermission`](#missingMicrophonePermission)

<a name="invalidToken"></a>

## `invalidToken`

### Description

Thrown when the token used for making a call is invalid or missing some mandatory fields.

<a name="expiredToken"></a>

## `expiredToken`

### Description

Thrown when the token used for making a call has expired.

<a name="noInternetConnection"></a>

## `noInternetConnection`

### Description

Thrown when the internet connection is not available.

<a name="invalidCustomData"></a>

## `invalidCustomData`

### Description

Thrown when the custom data JSON used for making a call is invalid or exceeds the maximum size of 256 bytes.

<a name="invalidDestination"></a>

## `invalidDestination`

### Description

Thrown when a destination number / identity is invalid (empty or contains illegal characters).

<a name="callInProgress"></a>

## `callInProgress`

### Description

Thrown when another call is already in progress.

<a name="missingMicrophonePermission"></a>

## `missingMicrophonePermission`

### Description

Thrown when the microphone permission is not accepted.
