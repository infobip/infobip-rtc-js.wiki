Describes the destination of an outgoing WhatsApp call. At least one of `phoneNumber` or `bsuid` must be provided.

- [`phoneNumber?: string`](#phone-number)
- [`bsuid?: string`](#bsuid)

\
\
<a id="phone-number"></a>

## `phoneNumber`

### Description

Phone number of the WhatsApp user to call. May contain only digits, with an optional leading `+`.

\
\
<a id="bsuid"></a>

## `bsuid`

### Description

WhatsApp Business-Scoped User ID (BSUID) of the user to call. It must match the format `CC.<id>` or `CC.ENT.<id>`, where
`CC` is a two-letter uppercase country code and `<id>` consists of 1 to 128 alphanumeric characters.

### Example

```javascript
let destinationByPhoneNumber = {phoneNumber: '41793026727'};
let destinationByBsuid = {bsuid: 'US.13491208655302741918'};
```
