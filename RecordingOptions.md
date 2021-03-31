* [`static builder()`](#builder)
* [`audio()`](#audio)
* [`video()`](#video)
\
\
<a name="builder"></a>
## `static builder()`

### Description
Creates builder instance used to build a new instance of `RecordingOptions`.

### Arguments
none

### Returns
[`RecordingOptionsBuilder`](./RecordingOptionsBuilder) - instance of builder.

### Example
```
let recordingOptionsBuilder = RecordingOptions.builder();
let recordingOptions = recordingOptionsBuilder.build();
```
\
\
<a name="audio"></a>
## `audio()`

### Description
Getter for `audio` field. 

### Arguments
none

### Returns
`boolean` - Value of `audio` field.

### Example
```
let recordingOptions = RecordingOptions.builder().setAudio(true).build();
console.log('Call with recorded audio: %s', recordingOptions.audio);
```
\
\
<a name="video"></a>
## `video()`

### Description
Getter for `video` field. 

### Arguments
none

### Returns
`boolean` - Value of `video` field.

### Example
```
let recordingOptions = RecordingOptions.builder().setVideo(true).build();
console.log('Call with recorded video: %s', recordingOptions.video);
```
