* [`static builder()`](#builder)
* [`from()`](#from)


<a name="builder"></a>
## `static builder()`

### Description
Creates builder instance used to build new instance of `CallPhoneNumberOptions`.

### Arguments
none

### Returns
[`CallPhoneNumberOptionsBuilder`](./CallPhoneNumberOptionsBuilder) - instance of builder.

### Example
```
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
let callPhoneNumberOptions = callPhoneNumberOptionsBuilder.build();
```

<a name="from"></a>
## `from()`

### Description
Getter for `from` field.

### Arguments
none

### Returns
`string` - Value of `from` field.

### Example
```
let callPhoneNumberOptions = CallPhoneNumberOptions.builder().setFrom('33712345678').build();
Log.d("WebRTC", "Call from number " + callPhoneNumberOptions.from);
```