* [`static builder()`](#builder)
* [`from()`](#from)
* [`audio(): boolean`](#audio)
* [`recording(): RecordingOptions`](#recording)
\
\
<a name="builder"></a>
## `static builder()`

### Description
Creates builder instance used to build a new instance of `CallPhoneNumberOptions`.

### Arguments
none

### Returns
[`CallPhoneNumberOptionsBuilder`](./CallPhoneNumberOptionsBuilder) - instance of builder.

### Example
```
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
let callPhoneNumberOptions = callPhoneNumberOptionsBuilder.build();
```
\
\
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
console.log('Call from number %s', callPhoneNumberOptions.from);
```
\
\
<a name="audio"></a>
## `audio(): boolean`

### Description
Getter for `audio` field.

### Arguments
none

### Returns
`boolean` - Value of `audio` field.

### Example
```
let callPhoneNumberOptions = CallPhoneNumberOptions.builder().setAudio(false).build();
console.log('Call has local audio enabled %s', callPhoneNumberOptions.audio());
```
\
\
<a name="recording"></a>
## `recording(): RecordingOptions`

### Description
Getter for `recording` field.

### Arguments
none

### Returns
[`RecordingOptions`](./RecordingOptions) - Value of `recording` field.

### Example
```
let callPhoneNumberOptions = CallPhoneNumberOptions.builder().setRecording(RecordingOptions.builder().setAudio(true).build()).build();
console.log('Call audio stream will be recorded %s', callPhoneNumberOptions.recording().audio());
```