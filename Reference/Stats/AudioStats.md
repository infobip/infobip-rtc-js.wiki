- [`codec: string`](#codec)
- [`roundTripTime: number`](#round-trip-time)
- [`packetsSent: number`](#packets-sent)
- [`bytesSent: number`](#bytes-sent)
- [`retransmittedPacketsSent: number`](#retransmitted-bytes-sent)
- [`retransmittedBytesSent: number`](#retransmitted-packets-sent)
- [`packetsReceived: number`](#packets-received)
- [`bytesReceived: number`](#bytes-received)
- [`packetsLost: number`](#packets-lost)
- [`jitter: number`](#jitter)

\
\
<a id="codec"></a>

## `codec`

### Description

Writable [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string) property 
representing the codec being used for encoding and decoding media streams in the corresponding call.

\
\
<a id="round-trip-time"></a>

## `roundTripTime`

### Description

Writable [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) property 
representing the time, measured in milliseconds, it takes for a network packet to travel from the sender to the receiver 
and back.

\
\
<a id="packets-sent"></a>

## `packetsSent`

### Description

Writable [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) property 
representing the number of network packets transmitted from the sender's end during a specific time interval.

\
\
<a id="bytes-sent"></a>

## `bytesSent`

### Description

Writable [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) property 
representing the amount of data, measured in bytes, that is transmitted from the sender's end during a specific time 
interval.

\
\
<a id="retransmitted-bytes-sent"></a>

## `retransmittedBytesSent`

### Description

Writable [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) property 
representing the amount of data, measured in bytes, that is retransmitted from the sender's end during a specific time 
interval.

\
\
<a id="retransmitted-packets-sent"></a>

## `retransmittedPacketsSent`

### Description

Writable [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)  property 
representing the number of network packets retransmitted from the sender's end during a specific time interval.

\
\
<a id="packets-received"></a>

## `packetsReceived`

### Description

Writable [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) property 
representing the number of network packets received at the receiver's end during a specific time interval.

\
\
<a id="bytes-received"></a>

## `bytesReceived`

### Description

Writable [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) property 
representing the amount of data, measured in bytes, that is received at the receiver's end during a specific time interval.

\
\
<a id="packets-lost"></a>

## `packetsLost`

### Description

Writable [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) property 
representing the number of network packets that are lost during transmission from the sender's end to the receiver's end.

\
\
<a id="jitter"></a>

## `jitter`

### Description

Writable [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) property 
representing the deviation in the arrival time of packets during transmission, measured in milliseconds.