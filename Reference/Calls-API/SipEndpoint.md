# `extends` [`Endpoint`](./Endpoint)

- [`constructor()`](#constructor)
\
\
<a name="constructor"></a>

## `constructor()`

### Description

Creates a new instance of `SipEndpoint`.

### Arguments

- `none`

### Returns

- `none`

### Example

```javascript
let sipEndpoint = new SipEndpoint();
sipEndpoint.username = "username";
console.log(`This endpoints identifier is: ${sipEndpoint.identifier()} and the display identifier is: ${sipEndpoint.displayIdentifier()`);
```
