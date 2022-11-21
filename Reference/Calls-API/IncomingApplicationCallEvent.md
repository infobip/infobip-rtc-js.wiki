- [`constructor(incomingCall: IncomingApplicationCall, customData: Map<string, string>)`](#constructor)
- [`incomingCall(): IncomingApplicationCall`](#incoming-call)
- [`customData(): CustomData`](#custom-data)
\
\
<a name="constructor"></a>

## `constructor(incomingCall: IncomingApplicationCall, customData: CustomData)`

### Description

Creates a new instance of `IncomingApplicationCallEvent`.

### Arguments

- `incomingCall`: [`IncomingApplicationCall`](./IncomingApplicationCall) - The incoming call object for this event.
- `customData`: `CustomData` - Custom data type that is defined as an object of key-value string pairs
The custom data sent with this incoming call.

### Returns

- `none`

### Example

```javascript
let incomingApplicationCallEvent = new IncomingApplicationCallEvent(incomingCall, {"city":"New York"});
```

\
\
<a name="incoming-call"></a>

## `incomingCall()`

### Description

Getter for the `incomingCall` field.

### Arguments

- `none`

### Returns

- [`IncomingApplicationCall`](./IncomingApplicationCall) - Represents the incoming call object for this event.

### Example

```javascript
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-application-call', (incomingApplicationCallEvent) => {
    incomingApplicationCallEvent.incomingCall().accept();
});
```

\
\
<a name="custom-data"></a>

## `customData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- `CustomData` - Value of the `customData` field, defined as an object of key-value string pairs, containing custom additional information.

### Example

```javascript
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-application-call', function (incomingApplicationCallEvent) {
    console.log(`Incoming application call custom data: ${JSON.stringify(incomingApplicationCallEvent.customData)}`);
});
```
