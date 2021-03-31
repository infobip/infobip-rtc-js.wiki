* [`setVideo(_video: boolean)`](#setVideo)
* [`setAudio(_audio: boolean)`](#setAudio)
* [`build()`](#build)
\
\
<a name="setVideo"></a>
## `setVideo(video)`

### Description
Setter for `video` field. 

### Arguments
`video`: *boolean* - `true` if we should enable video recording for this call. If not set by this method, we consider that video recording is not enabled and is set to `false`.

### Returns
[`RecordingOptionsBuilder`](./RecordingOptionsBuilder) - instance of builder.

### Example
```
let recordingOptionsBuilder = RecordingOptions.builder();
recordingOptionsBuilder.setVideo(true);
```
\
\
<a name="setAudio"></a>
## `setAudio(audio)`

### Description
Setter for `audio` field. 

### Arguments
`audio`: *boolean* - `true` if we should enable audio recording for this call. If not set by this method, we consider that audio recording is not enabled and is set to `false`.

### Returns
[`RecordingOptionsBuilder`](./RecordingOptionsBuilder) - instance of builder.

### Example
```
let recordingOptionsBuilder = RecordingOptions.builder();
recordingOptionsBuilder.setAudio(false);
```
\
\
<a name="build"></a>
## `build()`

### Description
Builds a new instance of `RecordingOptions`.

### Arguments
none

### Returns
[`RecordingOptions`](./RecordingOptions) - instance of `RecordingOptions`.

### Example
```
let recordingOptionsBuilder = RecordingOptions.builder();
let recordingOptions = recordingOptionsBuilder.build();
```