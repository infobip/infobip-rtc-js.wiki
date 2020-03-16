* [`setFrom(_from: string)`](#setFrom)
* [`build()`](#build)

<a name="setFrom"></a>
## `setFrom(from)`

### Description
Setter for `from` field.

### Arguments
`from`: *string* - configures what should appear as caller to calling party, when incoming call is received.

### Returns
[`CallPhoneNumberOptionsBuilder`](./CallPhoneNumberOptionsBuilder) - instance of builder.

### Example
```
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
callPhoneNumberOptionsBuilder.setFrom('33712345678');
```

<a name="build"></a>
## `build()`

### Description
Builds new instance of `CallPhoneNumberOptions`.

### Arguments
none

### Returns
[`CallPhoneNumberOptions`](./CallPhoneNumberOptions) - instance of `CallPhoneNumberOptions`.

### Example
```
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
let callPhoneNumberOptions = callPhoneNumberOptionsBuilder.build();
```