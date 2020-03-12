* [`constructor([private _from: string])`](#constructor)
* [`from()`](#from)

<a name="constructor"></a>
## `constructor([from])`

### Description
Creates new instance using given parameters.

### Arguments
* `[from=undefined]`: *string* - configures what should appear as caller to calling party, when incoming call is received.

### Returns
[`CallPhoneNumberOptions`](./CallPhoneNumberOptions.md) - Created instance.

### Example
```
let callPhoneNumberOptions = new CallPhoneNumberOptions('33712345678');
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
let callPhoneNumberOptions = new CallPhoneNumberOptions('33712345678');
Log.d("WebRTC", "Call from number " + callPhoneNumberOptions.from);
```