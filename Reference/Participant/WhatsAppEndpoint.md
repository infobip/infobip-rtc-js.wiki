# `extends` [`Endpoint`](./Endpoint)

- [`constructor(phoneNumber?: string, bsuid?: string, displayName?: string)`](#constructor)
- [`type: EndpointType`](#endpoint-type)
- [`phoneNumber: string`](#phone-number)
- [`bsuid: string`](#bsuid)
- [`displayName: string`](#display-name)
- [`identifier: string`](#identifier)
- [`displayIdentifier: string | null`](#display-identifier)

\
\
<a id="constructor"></a>

## `constructor(phoneNumber, bsuid, displayName)`

### Description

Creates a new instance of `WhatsAppEndpoint`.

### Arguments

- `phoneNumber`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Optional phone number of the participant on this endpoint.
- `bsuid`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Optional WhatsApp Business-Scoped User ID (BSUID) of the participant on this endpoint.
- `displayName`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Optional display name of the participant on this endpoint.

### Example

```javascript
let whatsAppEndpoint = new WhatsAppEndpoint("41793026727", "US.13491208655302741918", "Alice");
console.log(`This endpoints identifier is: ${whatsAppEndpoint.identifier} and the display identifier is: ${whatsAppEndpoint.displayIdentifier}`);
```

\
\
<a id="endpoint-type"></a>

## `type`

### Description

Returns `WHATSAPP` as the type of this endpoint.

### Arguments

- `none`

### Returns

- [`EndpointType`](./EndpointType) - Type of this endpoint.

### Example

```javascript
console.log(`Type of this endpoint: ${endpoint.type}`);
```

\
\
<a id="phone-number"></a>

## `phoneNumber`

### Description

Returns the phone number of the participant on this endpoint, if known.

### Example

```javascript
console.log(`Phone number of the participant on this endpoint: ${endpoint.phoneNumber}`);
```

\
\
<a id="bsuid"></a>

## `bsuid`

### Description

Returns the WhatsApp Business-Scoped User ID (BSUID) of the participant on this endpoint, if known.

### Example

```javascript
console.log(`BSUID of the participant on this endpoint: ${endpoint.bsuid}`);
```

\
\
<a id="display-name"></a>

## `displayName`

### Description

Returns the display name of the participant on this endpoint, if known.

### Example

```javascript
console.log(`Display name of the participant on this endpoint: ${endpoint.displayName}`);
```

\
\
<a id="identifier"></a>

## `identifier`

### Description

Returns the value of the identifier on this endpoint. It is the participant's phone number if available, otherwise
their BSUID.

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
<a id="display-identifier"></a>

## `displayIdentifier`

### Description

Returns the value of the display identifier on this endpoint. It is the participant's display name if available,
otherwise their phone number, otherwise `null`.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | `null` -
  Display identifier of the participant on this endpoint

### Example

```javascript
console.log(`Display identifier of the participant on this endpoint: ${endpoint.displayIdentifier}`);
```
