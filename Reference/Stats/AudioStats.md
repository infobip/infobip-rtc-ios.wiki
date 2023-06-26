- [`codec: String`](#codec)
- [`roundTripTime: Int64`](#round-trip-time)
- [`packetsSent: Int64`](#packets-sent)
- [`bytesSent: Int64`](#bytes-sent)
- [`retransmittedPacketsSent: Int64`](#retransmitted-bytes-sent)
- [`retransmittedBytesSent: Int64`](#retransmitted-packets-sent)
- [`packetsReceived: Int64`](#packets-received)
- [`bytesReceived: Int64`](#bytes-received)
- [`packetsLost: Int64`](#packets-lost)
- [`jitter: Int64`](#jitter)

\
\
<a name="codec"></a>

## `codec`

### Description

Writable [`String`](https://developer.apple.com/documentation/swift/string) property representing the codec being used 
for encoding and decoding media streams in the corresponding call.

\
\
<a name="round-trip-time"></a>

## `roundTripTime`

### Description

Writable [`Int64`](https://developer.apple.com/documentation/swift/int64) property representing the time, measured in 
milliseconds, it takes for a network packet to travel from the sender to the receiver and back.

\
\
<a name="packets-sent"></a>

## `packetsSent`

### Description

Writable [`Int64`](https://developer.apple.com/documentation/swift/int64) property representing the number of network 
packets transmitted from the sender's end during a specific time interval.

\
\
<a name="bytes-sent"></a>

## `bytesSent`

### Description

Writable [`Int64`](https://developer.apple.com/documentation/swift/int64) property representing the amount of data, 
measured in bytes, that is transmitted from the sender's end during a specific time interval.

\
\
<a name="retransmitted-bytes-sent"></a>

## `retransmittedBytesSent`

### Description

Writable [`Int64`](https://developer.apple.com/documentation/swift/int64) property representing the amount of data, 
measured in bytes, that is retransmitted from the sender's end during a specific time interval.

\
\
<a name="retransmitted-packets-sent"></a>

## `retransmittedPacketsSent`

### Description

Writable [`Int64`](https://developer.apple.com/documentation/swift/int64) property representing the number of network 
packets retransmitted from the sender's end during a specific time interval.

\
\
<a name="packets-received"></a>

## `packetsReceived`

### Description

Writable [`Int64`](https://developer.apple.com/documentation/swift/int64) property representing the number of network 
packets received at the receiver's end during a specific time interval.

\
\
<a name="bytes-received"></a>

## `bytesReceived`

### Description

Writable [`Int64`](https://developer.apple.com/documentation/swift/int64) property representing the amount of data, 
measured in bytes, that is received at the receiver's end during a specific time interval.

\
\
<a name="packets-lost"></a>

## `packetsLost`

### Description

Writable [`Int64`](https://developer.apple.com/documentation/swift/int64) property representing the number of network 
packets that are lost during transmission from the sender's end to the receiver's end.

\
\
<a name="jitter"></a>

## `jitter`

### Description

Writable [`Int64`](https://developer.apple.com/documentation/swift/int64) property representing the deviation in the 
arrival time of packets during transmission, measured in milliseconds.
