- [`static builder(): CallOptionsBuilder`](#builder)
- [`audio(): boolean`](#audio)
- [`video(): boolean`](#video)
- [`recording(): RecordingOptions`](#recording)
- [`audioOptions(): AudioOptions`](#audio-options)
- [`videoOptions(): VideoOptions`](#video-options)
- [`customData(): any`](#custom-data)
\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `CallOptions`.

### Arguments

- `none`

### Returns

- [`CallOptionsBuilder`](./CallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let callOptionsBuilder = CallOptions.builder();
let callOptions = callOptionsBuilder.build();
```

\
\
<a name="audio"></a>

## `audio()`

### Description

Getter for the `audio` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
Value of the `audio` field indicating whether the call should include local audio.

### Example

```javascript
let callOptions = CallOptions.builder().setAudio(false).build();
console.log(`Call with muted audio: ${callOptions.audio}`);
```

\
\
<a name="video"></a>

## `video()`

### Description

Getter for the `video` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
Value of the `video` field indicating whether the call should include local video.

### Example

```javascript
let callOptions = CallOptions.builder().setVideo(true).build();
console.log(`Call with video: ${callOptions.video}`);
```

\
\
<a name="recording"></a>

## `recording()`

### Description

Getter for the `recording` field.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) -
Value of the `RecordingOptions` field indicating what recording configuration should be used for the call.

### Example

```javascript
let recordingOptions = RecordingOptions.builder().setAudio(true).setVideo(true).build();
let callOptions = CallOptions.builder().setVideo(true).setRecording(recordingOptions).build();
```

\
\
<a name="audio-options"></a>

## `audioOptions()`

### Description

Getter for the `audioOptions` field.

### Arguments

- `none`

### Returns

- [`AudioOptions`](./Calls-API/AudioOptions) - Value of the `AudioOptions` field indicating what configuration should be used for
  the audio.

### Example

```javascript
let audioOptions = AudioOptions.builder().setAudio(true).build();
let callOptions = CallOptions.builder().setAudioOptions(audioOptions).build();
```

\
\
<a name="video-options"></a>

## `videoOptions()`

### Description

Getter for the `videoOptions` field.

### Arguments

- `none`

### Returns

- [`VideoOptions`](./VideoOptions) - Value of the `VideoOptions` field indicating what configuration should be used for
  the local video.

### Example

```javascript
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build();
let callOptions = CallOptions.builder().setVideo(true).setVideoOptions(videoOptions).build();
```

\
\
<a name="custom-data"></a>

## `customData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- `any` - Value of the `customData` field containing custom additional information.

### Example

```javascript
let callOptions = CallOptions.builder().setCustomData({city: "New York"}).build();
console.log(`Call with customData options: ${JSON.stringify(callOptions.customData())}`);
```
