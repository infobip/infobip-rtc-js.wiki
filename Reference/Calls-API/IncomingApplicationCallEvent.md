- [`constructor(incomingCall: IncomingApplicationCall, customData: Map<string, string>)`](#constructor)
- [`incomingCall(): IncomingApplicationCall`](#incoming-call)
- [`customData(): any`](#custom-data)
\
\
<a name="constructor"></a>

## `constructor(incomingCall: IncomingApplicationCall, customData: Map<string, string>)`

### Description

Creates a new instance of `IncomingApplicationCallEvent`.

### Arguments

- `incomingCall`: [`IncomingApplicationCall`](./IncomingApplicationCall) - The incoming call object for this event.
- `customData`: [`Map<string, string>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) -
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

- `any` - Value of the `customData` field containing custom additional information.

### Example

```javascript
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-application-call', function (incomingApplicationCallEvent) {
    console.log(`Incoming application call custom data: ${JSON.stringify(incomingApplicationCallEvent.customData)}`);
});
```
