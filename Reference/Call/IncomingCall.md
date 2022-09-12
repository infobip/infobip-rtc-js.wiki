# `extends` [`Call`](./Call)

- [`accept(options?: CallOptions): void`](#accept-with-options)
- [`decline(): void`](#decline)
\
\
<a name="accept-with-options"></a>

## `accept(options?)`

### Description

Accepts the incoming call with additional call options, which ends up in both parties receiving the `established` event,
after accept is processed by Infobip WebRTC platform.

### Arguments

- `options`: [`CallOptions`](./CallOptions) - Optional additional options to be used when accepting an incoming call.

### Returns

- `none`

### Example

```javascript
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-call', (incomingCallEvent) => {
    incomingCallEvent.incomingCall.accept(CallOptions.builder().setVideo(true).build());
});
```

\
\
<a name="decline"></a>

## `decline()`

### Description

Declines the incoming call, which ends up in both parties receiving the `hangup` event,
after decline is processed by Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `none`

### Example

```javascript
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-call', function (incomingCallEvent) {
    incomingCallEvent.incomingCall.decline();
});
```
