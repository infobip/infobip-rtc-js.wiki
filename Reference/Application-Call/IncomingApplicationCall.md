# `extends` [`ApplicationCall`](./ApplicationCall)

- [`from(): string`](#from)
- [`fromDisplayName(): string | null`](#from-display-name)
- [`accept(options?: ApplicationCallOptions): void`](#accept)
- [`decline(options?: DeclineOptions): void`](#decline)

\
\
<a name="from"></a>

## `from()`

### Description

Returns the identifier of the caller that made the call.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
Represents the identifier of the caller.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-application-call', (incomingApplicationCallEvent) => {
    let incomingCall = incomingApplicationCallEvent.incomingCall;
    console.log(`Incoming call caller name: ${incomingCall.from()}`);
});
```

\
\
<a name="from-display-name"></a>

## `fromDisplayName()`

### Description

Returns the display identifier of the caller.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
Represents the display identifier of the caller.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-application-call', (incomingApplicationCallEvent) => {
    let incomingCall = incomingApplicationCallEvent.incomingCall;
    console.log(`Incoming call caller name: ${incomingCall.fromDisplayName()}`);
});
```

\
\
<a name="accept"></a>

## `accept(options)`

### Description

Accepts the incoming call:

### Arguments

- `options`: [`ApplicationCallOptions`](./ApplicationCallOptions) - Optional additional options to be used when accepting an incoming call.

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-application-call', (incomingApplicationCallEvent) => {
    incomingApplicationCallEvent.incomingCall.accept(ApplicationCallOptions.builder().setVideo(true).build());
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
infobipRTC.on('incoming-application-call', (incomingApplicationCallEvent) => {
    incomingApplicationCallEvent.incomingCall.decline(DeclineOptions.builder().setDeclineOnAllDevices(true).build());
});
```
