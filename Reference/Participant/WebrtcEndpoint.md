# `extends` [`Endpoint`](./Endpoint)

- [`constructor(identity: string, displayName: string)`](#constructor)
- [`type: EndpointType`](#endpoint-type)
- [`identifier: string`](#identifier)
- [`displayIdentifier: string | null`](#display-identifier)

\
\
<a name="constructor"></a>

## `constructor(identity, displatName)`

### Description

Creates a new instance of `WebrtcEndpoint`.

### Arguments

- `identity`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Identifier of the participant on this endpoint
- `displatName`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Display name of the participant on this endpoint

### Example

```javascript
let webrtcEndpoint = new WebrtcEndpoint("identity", "displayName");
console.log(`This endpoints identifier is: ${webrtcEndpoint.identifier} and the display identifier is: ${webrtcEndpoint.displayIdentifier}`);
```

\
\
<a name="endpoint-type"></a>

## `type`

### Description

Returns `WEBRTC` as the type of this endpoint.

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

Returns the value of the display identifier on this endpoint represented by the participant's display name.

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

Returns the value of the participant's display identifier on this endpoint as a [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String).

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Display identifier of the participant on this endpoint

### Example

```javascript
console.log(`Display identifier of the participant on this endpoint: ${endpoint.displayIdentifier}`);
```