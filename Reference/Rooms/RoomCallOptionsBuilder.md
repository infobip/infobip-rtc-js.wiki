- [`setAudio(audio: boolean): RoomCallOptionsBuilder`](#set-audio)
- [`setAudioOptions(audioOptions: AudioOptions): RoomCallOptionsBuilder`](#set-audio-options)
- [`setVideo(video: boolean): RoomCallOptionsBuilder`](#set-video)
- [`setVideoOptions(videoOptions: VideoOptions): RoomCallOptionsBuilder`](#set-video-options)
- [`setDataChannel(dataChannel: boolean): RoomCallOptionsBuilder`](#set-data-channel)
- [`build(): RoomCallOptions`](#build)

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

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let roomCallOptionsBuilder = RoomCallOptions.builder();
roomCallOptionsBuilder.setAudio(false);
```

\
\
<a name="set-audio-options"></a>

## `setAudioOptions(audioOptions)`

### Description

Setter for the `audioOptions` field.

### Arguments

- `audioOptions`: [`AudioOptions`](./AudioOptions) - Configuration used for the audio in the call.

### Returns

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptions = AudioOptions.builder().setAudioFilter(audioFilterObject).build()
let roomCallOptionsBuilder = RoomCallOptions.builder();
roomCallOptionsBuilder.setAudioOptions(audioOptions);
```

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

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let roomCallOptionsBuilder = CallOptions.builder();
roomCallOptionsBuilder.setVideo(true);
```

\
\
<a name="set-video-options"></a>

## `setVideoOptions(videoOptions)`

### Description

Setter for the `videoOptions` field.

### Arguments

- `videoOptions`: [`VideoOptions`](./VideoOptions) - Configuration used for the local video in the room call.

### Returns

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build()
let roomCallOptionsBuilder = RoomCallOptions.builder();
roomCallOptionsBuilder.setVideoOptions(videoOptions);
```

\
\
<a name="set-data-channel"></a>

## `setDataChannel(dataChannel)`

### Description

Setter for the `dataChannel` field.

### Arguments

- `dataChannel`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  `true` if the data channel should be created for the room call. Disabled by default.

### Returns

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let roomCallOptionsBuilder = RoomCallOptions.builder();
roomCallOptionsBuilder.setDataChannel(true);
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `RoomCallOptions`.

### Arguments

- `none`

### Returns

- [`RoomCallOptions`](./RoomCallOptions) - Instance of the `RoomCallOptions`.

### Example

```javascript
let roomCallOptionsBuilder = RoomCallOptions.builder();
let roomCallOptions = roomCallOptionsBuilder.build();
```
