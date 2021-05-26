* [`noPeerConnection`](#noPeerConnection)
* [`invalidDtmfConfigNoAudioTrack`](#invalidDtmfConfigNoAudioTrack)
* [`invalidDtmfTone`](#invalidDtmfTone)

<a name="noPeerConnection"></a>

## `noPeerConnection`

### Description

Thrown when DTMF sender cannot be created due to peer connection not being created.

<a name="invalidDtmfConfigNoAudioTrack"></a>

## `invalidDtmfConfigNoAudioTrack`

### Description

Thrown when there is no local audio track attached to the peer connection.

<a name="invalidDtmfTone"></a>

## `invalidDtmfTone`

### Description

Thrown when DTMF tone contains illegal characters.

Allowed DTMF characters are:

* digits: `0` to `9`
* letters: `A` to `D`
* symbols: `*` and `#`
