- [`invalidToken`](#invalid-token)
- [`expiredToken`](#expired-token)
- [`noInternetConnection`](#no-internet-connection)
- [`invalidDestination`](#invalid-destination)
- [`invalidCustomData`](#invalid-custom-data)
- [`callInProgress`](#call-in-progress)
- [`missingMicrophonePermission`](#missing-microphone-permission)

<a name="invalid-token"></a>

## `invalidToken`

### Description

Thrown when the token used for making a call is invalid or missing some mandatory fields.

<a name="expired-token"></a>

## `expiredToken`

### Description

Thrown when the token used for making a call has expired.

<a name="no-internet-connection"></a>

## `noInternetConnection`

### Description

Thrown when the internet connection is not available.

<a name="invalid-custom-data"></a>

## `invalidCustomData`

### Description

Thrown when the custom data JSON used for making a call is invalid or exceeds the maximum size of 256 bytes.

<a name="invalid-destination"></a>

## `invalidDestination`

### Description

Thrown when a destination number / identity is invalid (empty or contains illegal characters).

<a name="call-in-progress"></a>

## `callInProgress`

### Description

Thrown when another call is already in progress.

<a name="missing-microphone-permission"></a>

## `missingMicrophonePermission`

### Description

Thrown when the microphone permission is not accepted.
