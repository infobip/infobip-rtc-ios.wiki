- [`invalidToken`](#invalid-token)
- [`expiredToken`](#expired-token)
- [`noInternetConnection`](#no-internet-connection)
- [`invalidDestination`](#invalid-destination)
- [`invalidRoomName`](#invalid-room-name)
- [`invalidCallerIdentifier`](#invalid-caller-identifier)
- [`invalidCustomData`](#invalid-custom-data)
- [`applicationCallInProgress`](#application-call-in-progress)
- [`callInProgress`](#call-in-progress)
- [`roomCallInProgress`](#room-call-in-progress)
- [`missingMicrophonePermission`](#missing-microphone-permission)
- [`userMediaUpdating`](#user-media-updating)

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

<a name="invalid-room-name"></a>

## `invalidRoomName`

### Description

Thrown when a room name is invalid (empty or contains illegal characters).

<a name="invalid-caller-identifier"></a>

## `invalidCallerIdentifier`

### Description

Thrown when a phone number, which is displayed on the called device as the Caller ID, is invalid (empty or contains illegal characters).

<a name="application-call-in-progress"></a>

## `applicationCallInProgress`

### Description

Thrown when there is an active application call already in progress.

<a name="call-in-progress"></a>

## `callInProgress`

### Description

Thrown when there is an active call already in progress.

<a name="room-call-in-progress"></a>

## `roomCallInProgress`

### Description

Thrown when there is an active room call already in progress.

<a name="missing-microphone-permission"></a>

## `missingMicrophonePermission`

### Description

Thrown when the microphone permission is not accepted.

<a name="user-media-updating"></a>

## `userMediaUpdating`

### Description

Thrown when the updating of the user media is already in progress.
