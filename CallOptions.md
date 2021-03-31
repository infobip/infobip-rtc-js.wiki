* [`static builder()`](#builder)
* [`audio()`](#audio)
* [`video()`](#video)
* [`recording()`](#recording)
* [`videoOptions()`](#videoOptions)
* [`customData()`](#customData)
\
\
<a name="builder"></a>
## `static builder()`

### Description
Creates builder instance used to build a new instance of `CallOptions`.

### Arguments
none

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - instance of builder.

### Example
```
let callOptionsBuilder = CallOptions.builder();
let callOptions = callOptionsBuilder.build();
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
let callOptions = CallOptions.builder().setAudio(false).build();
console.log('Call with muted audio: %s', callOptions.audio);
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
let callOptions = CallOptions.builder().setVideo(true).build();
console.log('Call with video: %s', callOptions.video);
```
\
\
<a name="recording"></a>
## `recording()`

### Description
Getter for `recording` field. 

### Arguments
none

### Returns
[`RecordingOptions`](./RecordingOptions) - instance of RecordingOptions object.

### Example
```
let recordingOptions = RecordingOptions.builder().setAudio(true).setVideo(true).build();
let callOptions = CallOptions.builder().setVideo(true).setRecording(recordingOptions).build();
```
\
\
<a name="videoOptions"></a>
## `videoOptions()`

### Description
Getter for `videoOptions` field. 

### Arguments
none

### Returns
[`VideoOptions`](./VideoOptions) - instance of VideoOptions object.

### Example
```
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build();
let callOptions = CallOptions.builder().setVideo(true).setVideoOptions(videoOptions).build();
```
\
\
<a name="customData"></a>
## `customData()`

### Description
Getter for `customData` field.

### Arguments
none

### Returns
`any` - Value of `customData` field.

### Example
```
let callOptions = CallOptions.builder().setCustomData({city: "New York"}).build();
console.log('Call with customData options: %s', JSON.stringify(callOptions.customData));
```
