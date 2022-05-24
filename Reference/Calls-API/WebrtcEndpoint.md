# `extends` [`Endpoint`](./Endpoint)

- [`constructor()`](#constructor)

- [`identifier: String`](#identifier)
- [`displayIdentifier: String`](#display-identifier)
\
\
<a name="constructor"></a>

## `constructor()`

### Description

Creates a new instance of `WebrtcEndpoint`.

### Arguments

- `none`

### Returns

- `none`

### Example

```javascript
let webrtcEndpoint = new WebrtcEndpoint();
webrtcEndpoint.identifier = "identifier";
webrtcEndpoint.displayIdentifier = "displayIdentifier";
console.log(`This endpoints identifier is: ${webrtcEndpoint.identifier()} and the display identifier is: ${webrtcEndpoint.displayIdentifier()`);
```

\
\
<a name="identifier"></a>

## `identifier` : [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)

Identifier of the participant on this endpoint
\
\
<a name="name"></a>

## `displayIdentifier` : [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)

Display identifier of the participant on this endpoint
