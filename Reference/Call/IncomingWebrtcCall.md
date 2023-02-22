# `extends` [`WebrtcCall`](./WebrtcCall), [`IncomingCall`](./IncomingCall)

- [`accept(options?: WebrtcCallOptions): void`](#accept)

\
\
<a name="accept"></a>

## `accept(options)`

### Description

Accepts the incoming WebRTC call:

### Arguments

- `options`: [`WebrtcCallOptions`](./WebrtcCallOptions) - Optional additional options to be used when accepting an incoming call.

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-webrtc-call', (incomingWebrtcCallEvent) => {
    incomingWebrtcCallEvent.incomingCall.accept(WebrtcCallOptions.builder().setVideo(true).build());
});
```
