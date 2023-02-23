- [`noPeerConnection`](#no-peer-connection)
- [`invalidDtmfConfigNoAudioTrack`](#invalid-dtmf-config-no-audio-track)
- [`invalidDtmfTone`](#invalid-dtmf-tone)

<a name="no-peer-connection"></a>

## `noPeerConnection`

### Description

Thrown when DTMF sender cannot be created due to peer connection not being created.

<a name="invalid-dtmf-config-no-audio-track"></a>

## `invalidDtmfConfigNoAudioTrack`

### Description

Thrown when there is no local audio track attached to the peer connection.

<a name="invalid-dtmf-tone"></a>

## `invalidDtmfTone`

### Description

Thrown when DTMF tone contains illegal characters.

Allowed DTMF characters are:

- digits: `0` to `9`
- letters: `A` to `D`
- symbols: `*` and `#`
