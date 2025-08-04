# `extends` [`Endpoint`](./Endpoint)

- [`websocketEndpointConfigId: String`](#websocket-endpoint-config-id)
- [`constructor(identifier: string, websocketEndpointConfigId: string)`](#constructor)
- [`type: EndpointType`](#endpoint-type)
- [`identifier: string`](#identifier)
- [`displayIdentifier: string`](#display-identifier)

\
\
<a name="websocket-endpoint-config-id"></a>

## `websocketEndpointConfigId` : [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)

Readonly property representing the ID of your websocket endpoint configuration.
\
\
<a name="constructor"></a>

## `constructor(identifier, websocketEndpointConfigId)`

### Description

Creates a new instance of `WebsocketEndpoint`.

### Arguments

- `identifier`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Identifier of the participant on this endpoint
- `websocketEndpointConfigId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - ID of your websocket endpoint configuration.

### Example

```javascript
let websocketEndpoint = new WebscoketEndpoint("identifier", "websocketEndpoitntConfigId");
console.log(`This endpoints identifier is: ${webrtcEndpoint.identifier} and the display identifier is: ${webrtcEndpoint.displayIdentifier}`);
```

\
\
<a name="endpoint-type"></a>

## `type`

### Description

Returns `WEBSOCKET` as the type of this endpoint.

### Arguments

- `none`

### Returns

- [`EndpointType`](./EndpointType)
  Identifier of the participant on this endpoint

### Example

```javascript
console.log(`Type of this endpoint: ${endpoint.type}`);
```

\
\
<a name="identifier"></a>

## `identifier`

### Description

Returns the value of the identifier on this endpoint represented by the participant's identifier.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Identifier of the participant on this endpoint

### Example

```javascript
console.log(`Identifier of the participant on this endpoint: ${endpoint.identifier}`);
```

\
\
<a name="display-identifier"></a>

## `displayIdentifier`

### Description

Returns the value of the display identifier on this endpoint represented by the participant's identifier.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Display identifier of the participant on this endpoint

### Example

```javascript
console.log(`Display identifier of the participant on this endpoint: ${endpoint.displayIdentifier}`);
```