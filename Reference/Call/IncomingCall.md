- [`accept(options?: CallOptions): void`](#accept)
- [`decline(options?: DeclineOptions): void`](#decline)

\
\
<a name="accept"></a>

## `accept(options)`

### Description

Accepts the incoming call.

### Arguments

- `options`: [`CallOptions`](./CallOptions) - Optional additional options to be used when accepting an incoming call.

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-webrtc-call', (incomingWebrtcCallEvent) => {
    incomingWebrtcCallEvent.incomingCall.accept(WebrtcCallOptions.builder().setVideo(true).build());
});
```

\
\
<a name="decline"></a>

## `decline(options)`

### Description

Declines the incoming call.

### Arguments

- `options`: [`DeclineOptions`](./DeclineOptions) - Optional additional option to decline an incoming call on all devices.

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-webrtc-call', (incomingWebrtcCallEvent) => {
    incomingWebrtcCallEvent.incomingCall.decline(DeclineOptions.builder().setDeclineOnAllDevices(true).build());
});
```
