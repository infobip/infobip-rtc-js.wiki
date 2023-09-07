- [`static builder(): RoomCallOptionsBuilder`](#builder)
- [`audio(): boolean`](#audio)
- [`audioOptions(): AudioOptions`](#audio-options)
- [`video(): boolean`](#video)
- [`videoOptions(): VideoOptions`](#video-options)
- [`recordingOptions(): RoomCallRecordingOptions`](#recording-options)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `RoomCallOptions`.

### Arguments

- `none`

### Returns

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let roomCallOptionsBuilder = RoomCallOptions.builder();
let roomCallOptions = roomCallOptionsBuilder.build();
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

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Value of
  the `audio` field indicating whether the call should include local audio.

### Example

```javascript
let roomCallOptions = RoomCallOptions.builder().setAudio(false).build();
console.log(`Room call with audio: ${roomCallOptions.audio}`);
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

- [`AudioOptions`](./AudioOptions) - Value of the `audioOptions` field indicating what configuration should be used for
  the audio.

### Example

```javascript
let audioOptions = AudiooOptions.builder().build();
let roomCallOptions = RoomCallOptions.builder().setAudioOptions(audioOptions).build();
let roomCallAudioOptions = roomCallOptions.audioOptions;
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

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Value of
  the `video` field indicating whether the call should include local video.

### Example

```javascript
let roomCallOptions = RoomCallOptions.builder().setVideo(true).build();
console.log(`Room call with video: ${roomCallOptions.video}`);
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

- [`VideoOptions`](./VideoOptions) - Value of the `videoOptions` field indicating what configuration should be used for
  the local video.

### Example

```javascript
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build();
let roomCallOptions = RoomCallOptions.builder().setVideo(true).setVideoOptions(videoOptions).build();
let roomCallVideoOptions = roomCallOptions.videoOptions;
```

\
\
<a name="recording-options"></a>

## `recordingOptions()`

### Description

Getter for the `recordingOptions` field.

### Arguments

- `none`

### Returns

- [`RoomCallRecordingOptions`](./RoomCallRecordingOptions) - Value of the `recordingOptions` field representing the
  recording configuration to be used for this room call.

### Example

```javascript
let recordingOptions = new RoomCallRecordingOptions("AUDIO_AND_VIDEO");
let roomCallOptions = RoomCallOptions.builder().setRecordingOptions(recordingOptions).build();
let roomCallRecordingOptions = roomCallOptions.recordingOptions;
```
