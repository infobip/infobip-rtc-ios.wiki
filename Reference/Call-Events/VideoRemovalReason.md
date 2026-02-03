- [`userRequest`](#user-request)
- [`activePresenterChanged`](#active-presenter-changed)
- [`roleChanged`](#role-changed)
- [`broadcastTimeout`](#broadcast-timeout)

\
\
<a name="user-request"></a>

## `userRequest`

### Description

Camera or screen share was removed upon the user's request.

\
\
<a name="active-presenter-changed"></a>

## `activePresenterChanged`

### Description

Screen share was removed due to video distribution configuration. There can only be one active presenter at a time.

\
\
<a name="role-changed"></a>

## `roleChanged`

### Description

Camera or screen share was removed as a consequence of a role transition.

\
\
<a name="broadcast-timeout"></a>

## `broadcastTimeout`

### Description

Broadcast screen share was removed because the broadcast extension timed out. This occurs when the broadcast is
started but frames are not being received within the expected timeframe.