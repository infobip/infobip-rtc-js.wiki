- [`setVideo(_video: boolean): CallOptionsBuilder`](#set-video)
- [`setAudio(_audio: boolean): CallOptionsBuilder`](#set-audio)
- [`setRecording(_recording: RecordingOptions): CallOptionsBuilder`](#set-recording)
- [`setVideoOptions(_videoOptions: VideoOptions): CallOptionsBuilder`](#set-video-options)
- [`setCustomData(_customData: any): CallOptionsBuilder`](#set-custom-data)
- [`build()`](#build)
\
\
<a name="set-video"></a>

## `setVideo(video)`

### Description

Setter for the `video` field.

### Arguments

- `video`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
`true` if the video should be enabled. Disabled by default.

### Returns

- [`CallOptionsBuilder`](./CallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setVideo(true);
```

\
\
<a name="set-audio"></a>

## `setAudio(audio)`

### Description

Setter for the `audio` field.

### Arguments

- `audio`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
`true` if the local audio should be enabled. Enabled by default.
Note, access to the microphone will still be requested even if audio is `false`.

### Returns

- [`CallOptionsBuilder`](./CallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setAudio(false);
```

\
\
<a name="set-recording"></a>

## `setRecording(recording)`

### Description

Setter for the `recording` field.

### Arguments

- `recording`: [`RecordingOptions`](./RecordingOptions) - Recording configuration that should be used for the call.

### Returns

- [`CallOptionsBuilder`](./CallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let recording = RecordingOptions.builder().setAudio(true).build();
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setRecording(recording);
```

\
\
<a name="set-video-options"></a>

## `setVideoOptions(videoOptions)`

### Description

Setter for the `videoOptions` field.

### Arguments

- `videoOptions`: [`VideoOptions`](./VideoOptions) - Configuration used for the local video in the call.

### Returns

- [`CallOptionsBuilder`](./CallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build()
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setVideoOptions(videoOptions);
```

\
\
<a name="set-custom-data"></a>

## `setCustomData(customData)`

### Description

Setter for the `customData` field.

### Arguments

- `customData`: `any` - Object containing custom additional information.
Empty by default. This object will be forwarded to the other peer in the incoming call event.
In case of using the [`callDynamicDestination`](./InfobipRTC#callDynamicDestination)
<img src="https://img.shields.io/badge/-Deprecated-lightgrey" height="15" /> method
this is the object that will be passed to your HTTP API when dynamically resolving destination.

### Returns

- [`CallOptionsBuilder`](./CallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let callOptionsBuilder = CallOptions.builder();
callOptionsBuilder.setCustomData({city: "New York"});
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `CallOptions`.

### Arguments

- `none`

### Returns

- [`CallOptions`](./CallOptions) - Instance of the `CallOptions`.

### Example

```javascript
let callOptionsBuilder = CallOptions.builder();
let callOptions = callOptionsBuilder.build();
```
