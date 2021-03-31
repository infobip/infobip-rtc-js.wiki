* [`setVideo(_video: boolean)`](#setVideo)
* [`setAudio(_audio: boolean)`](#setAudio)
* [`setRecording(_recording: RecordingOptions)`](#setRecording)
* [`setVideoOptions(_videoOptions: VideoOptions)`](#setVideoOptions)
* [`setCustomData(_customData: any)`](#setCustomData)
* [`build()`](#build)
\
\
<a name="setVideo"></a>
## `setVideo(video)`

### Description
Setter for `video` field. 

### Arguments
`video`: *boolean* - `true` if we should enable video for this call. If not set by this method, we consider that video is not enabled.

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - instance of builder.

### Example
```
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setVideo(true);
```
\
\
<a name="setAudio"></a>
## `setAudio(audio)`

### Description
Setter for `audio` field. 

### Arguments
`audio`: *boolean* - `true` if the user's microphone should be enabled at the start of the call, `false` if it should be muted. Default value is `true`. Note, access to the microphone will still be requested even if audio is `false`.

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - instance of builder.

### Example
```
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setAudio(false);
```
\
\
<a name="setRecording"></a>
## `setRecording(recording)`

### Description
Setter for `recording` field. 

### Arguments
`recording`: *RecordingOptions* - an object built with the [`RecordingOptionsBuilder`](./RecordingOptionsBuilder).

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - instance of builder.

### Example
```
let recording = RecordingOptions.builder().setAudio(true).build();
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setRecording(recording);
```
\
\
<a name="setVideoOptions"></a>
## `setVideoOptions(videoOptions)`

### Description
Setter for `videoOptions` field. 

### Arguments
`videoOptions`: *VideoOptions* - an object built with the [`VideoOptionsBuilder`](./VideoOptionsBuilder).

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - instance of builder.

### Example
```
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build()
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setVideoOptions(videoOptions);
```
\
\
<a name="setCustomData"></a>
## `setCustomData(customData)`

### Description
Setter for `customdata` field. 

### Arguments
`customData`: *any* - object containing custom data. If not set by this method, we consider that there are no custom data. This object will be forwarded to the other peer in [`IncomingCallEvent`](./IncomingCallEvent). In case of [`callDynamicDestination`](./InfobipRTC#callDynamicDestination) method this is object that we will pass to your HTTP API when dynamically resolving destination.

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - instance of builder.

### Example
```
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setCustomData({city: "New York"});
```
\
\
<a name="build"></a>
## `build()`

### Description
Builds a new instance of `CallOptions`.

### Arguments
none

### Returns
[`CallOptions`](./CallOptions) - instance of `CallOptions`.

### Example
```
let callOptionsBuilder = CallOptions.builder();
let callOptions = callOptionsBuilder.build();
```