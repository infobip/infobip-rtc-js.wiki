# `extends` [`Endpoint`](./Endpoint)

- [`constructor()`](#constructor)
\
\
<a name="constructor"></a>

## `constructor()`

### Description

Creates a new instance of `PhoneEndpoint`.

### Arguments

- `none`

### Returns

- `none`

### Example

```javascript
let phoneEndpoint = new PhoneEndpoint();
phoneEndpoint.phoneNumber = "phoneNumber";
console.log(`This endpoints identifier is: ${phoneEndpoint.identifier()} and the display identifier is: ${phoneEndpoint.displayIdentifier()`);
```
