# `extends` [`Call`](./Call)

* [`accept([options: CallOptions])`](#acceptWithOptions)
* [`decline()`](#decline)
\
\
<a name="acceptWithOptions"></a>
## `accept([options: CallOptions])`

### Description
Accepts incoming call with custom call options as optional parameter, which ends up in both parties receiving `established` event, after accept is processed by Infobip WebRTC platform.

### Arguments
* `options`: [`CallOptions`](./CallOptions) - Call options to be used for accepting a call. If not provided default options will be used.

### Returns
none

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-call', (incomingCallEvent) => {
    incomingCallEvent.incomingCall.accept(CallOptions.builder().setVideo(false).build());
    // or accept with default options
    incomingCallEvent.incomingCall.accept();
});
```
\
\
<a name="decline"></a>
## `decline()`

### Description
Declines incoming call, which ends up in both parties receiving `hangup` event with proper status, after decline is processed by Infobip WebRTC platform.

### Arguments
none

### Returns
none

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-call', function(incomingCallEvent) {
    incomingCallEvent.incomingCall.decline();
});
```
