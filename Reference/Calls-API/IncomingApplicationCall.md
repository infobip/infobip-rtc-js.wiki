# `extends` [`ApplicationCall`](./ApplicationCall)

- [`from(): String`](#from)
- [`fromDisplayName(): String`](#from-display-name)
- [`accept(options?: CallOptions): void`](#accept)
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
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-application-call', (incomingApplicationCallEvent) => {
    let incomingCall = incomingApplicationCallEvent.incomingCall();
    console.log(`Incoming call caller name: ${incomingCall.from()}`);
});
```

\
\
<a name="from-display-name"></a>

## `fromDisplayName()`

### Description

Returns the display identifier of the caller that made the call.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
Represents the display identifier of the caller.

### Example

```javascript
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-application-call', (incomingApplicationCallEvent) => {
    let incomingCall = incomingApplicationCallEvent.incomingCall();
    console.log(`Incoming call caller name: ${incomingCall.fromDisplayName()}`);
});
```

\
\
<a name="accept"></a>

## `accept(options?: CallOptions)`

### Description

Accepts the incoming call:

### Arguments

- `options`: [`CallOptions`](./CallOptions) - Optional additional options to be used when accepting an incoming call.

### Returns

- `none`

### Example

```javascript
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-application-call', (incomingApplicationCallEvent) => {
    incomingApplicationCallEvent.incomingCall().accept(CallOptions.builder().setVideo(true).build());
});
```

\
\
<a name="decline"></a>

## `decline(options?: DeclineOptions)`

### Description

Declines the incoming call.

### Arguments

- `options`: [`DeclineOptions`](./DeclineOptions) - Optional additional option to decline an incoming call on all devices. 

### Returns

- `none`

### Example

```javascript
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-application-call', (incomingApplicationCallEvent) => {
    incomingApplicationCallEvent.incomingCall().decline(DeclineOptions.builder().setDeclineOnAllDevices(true).build());
});
```
