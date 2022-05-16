- [`incomingCall(): Call`](#incomingCall)
- [`customData(): any`](#customData)
\
\
<a name="incomingCall"></a>

## `incomingCall()`

### Description

Getter for the `incomingCall` field.

### Arguments

- `none`

### Returns

- [`Call`](./Call) - Value of the `incomingCall` field that represents received incoming call.

### Example

```javascript
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-call', function (incomingCallEvent) {
    incomingCallEvent.incomingCall.accept();
});
```

\
\
<a name="customData"></a>

## `customData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- `any` - Value of the `customData` field that represents received additional information.

### Example

```javascript
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-call', function (incomingCallEvent) {
    console.log(`Incoming call custom data: ${JSON.stringify(incomingCallEvent.customData)}`);
});
```
