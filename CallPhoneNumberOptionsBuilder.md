* [`setFrom(_from: string)`](#setFrom)
* [`setAudio(audio: boolean)`](#setAudio)
* [`setRecording(recording: RecordingOptions)`](#setRecording)
* [`build()`](#build)
\
\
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
\
\
<a name="setAudio"></a>
## `setAudio(audio: boolean)`

### Description
Setter for `audio` field.

### Arguments
`audio`: *boolean* - configures whether local audio should be enabled or not. Default true.

### Returns
[`CallPhoneNumberOptionsBuilder`](./CallPhoneNumberOptionsBuilder) - instance of builder.

### Example
```
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
callPhoneNumberOptionsBuilder.setAudio(false);
```
\
\
<a name="setRecording"></a>
## `setRecording(recording: RecordingOptions)`

### Description
Setter for `recording` field.

### Arguments
`recording`: [`RecordingOptions`](./RecordingOptions) - configures recording options to be used for call.

### Returns
[`CallPhoneNumberOptionsBuilder`](./CallPhoneNumberOptionsBuilder) - instance of builder.

### Example
```
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
callPhoneNumberOptionsBuilder.setRecording(RecordingOptions.builder().setAudio(true).build());
```
\
\
<a name="build"></a>
## `build()`

### Description
Builds a new instance of `CallPhoneNumberOptions`.

### Arguments
none

### Returns
[`CallPhoneNumberOptions`](./CallPhoneNumberOptions) - instance of `CallPhoneNumberOptions`.

### Example
```
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
let callPhoneNumberOptions = callPhoneNumberOptionsBuilder.build();
```