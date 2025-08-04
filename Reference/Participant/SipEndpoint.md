# `extends` [`Endpoint`](./Endpoint)

- [`constructor(username: string)`](#constructor)
- [`type: EndpointType`](#endpoint-type)
- [`identifier: string`](#identifier)
- [`displayIdentifier: string`](#display-identifier)

\
\
<a name="constructor"></a>

## `constructor(username)`

### Description

Creates a new instance of `SipEndpoint`.

### Arguments

- `username`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Username of the participant on this endpoint

### Example

```javascript
let sipEndpoint = new SipEndpoint("username");
console.log(`This endpoints identifier is: ${sipEndpoint.identifier} and the display identifier is: ${sipEndpoint.displayIdentifier}`);
```

\
\
<a name="endpoint-type"></a>

## `type`

### Description

Returns `SIP` as the type of this endpoint.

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

Returns the value of the identifier on this endpoint represented by the participant's username.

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

Returns the value of the display identifier on this endpoint represented by the participant's username.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Display identifier of the participant on this endpoint

### Example

```javascript
console.log(`Display identifier of the participant on this endpoint: ${endpoint.displayIdentifier}`);
```