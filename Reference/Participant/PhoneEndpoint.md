# `extends` [`Endpoint`](./Endpoint)

- [`constructor(phoneNumber: string)`](#constructor)
- [`type: EndpointType`](#endpoint-type)
- [`identifier: string`](#identifier)
- [`displayIdentifier: string`](#display-identifier)

\
\
<a name="constructor"></a>

## `constructor(phoneNumber)`

### Description

Creates a new instance of `PhoneEndpoint`.

### Arguments

- `phoneNumber`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Phone number of the participant on this endpoint

### Example

```javascript
let phoneEndpoint = new PhoneEndpoint("phoneNumber");
console.log(`This endpoints identifier is: ${phoneEndpoint.identifier} and the display identifier is: ${phoneEndpoint.displayIdentifier}`);
```

\
\
<a name="endpoint-type"></a>

## `type`

### Description

Returns `PHONE` as the type of this endpoint.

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

Returns the value of the identifier on this endpoint represented by the participant's phone number.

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

Returns the value of the display identifier on this endpoint represented by the participant's phone number.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Display identifier of the participant on this endpoint

### Example

```javascript
console.log(`Display identifier of the participant on this endpoint: ${endpoint.displayIdentifier}`);
```