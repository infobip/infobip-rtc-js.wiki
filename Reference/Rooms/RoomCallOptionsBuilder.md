- [`setAudio(audio: boolean): RoomCallOptionsBuilder`](#set-audio)
- [`setAudioOptions(audioOptions: AudioOptions): RoomCallOptionsBuilder`](#set-audio-options)
- [`setVideo(video: boolean): RoomCallOptionsBuilder`](#set-video)
- [`setVideoOptions(videoOptions: VideoOptions): RoomCallOptionsBuilder`](#set-video-options)
- [`setRecordingOptions(recordingOptions: RoomCallRecordingOptions): RoomCallOptionsBuilder`](#set-recording-options)
- [`setCustomData(customData: CustomData): RoomCallOptionsBuilder`](#set-custom-data)
- [`setAutoRejoin(autoRejoin: boolean): RoomCallOptionsBuilder`](#set-auto-rejoin)
- [`setDataChannel(dataChannel: boolean): RoomCallOptionsBuilder`](#set-data-channel)
- [`build(): RoomCallOptions`](#build)

\
\
<a name="set-audio"></a>

## `setAudio(audio)`

### Description

Setter for the `audio` field.

### Arguments

- `audio`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - `true`
  if the local audio should be enabled. Enabled by default. Note, access to the microphone will still be requested even
  if audio is `false`.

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
let audioOptions = AudioOptions.builder().lowDataMode(true).build();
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

- `video`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -`true`
  if the video should be enabled. Disabled by default.

### Returns

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let roomCallOptionsBuilder = RoomCallOptions.builder();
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
<a name="set-recording-options"></a>

## `setRecordingOptions(recordingOptions)`

### Description

Setter for the `recordingOptions` field.

### Arguments

- `recordingOptions`: [`RoomCallRecordingOptions`](./RoomCallRecordingOptions) - Recording configuration to be used for
  the call.

### Returns

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let recordingOptions = new RoomCallRecordingOptions("AUDIO_AND_VIDEO");
let roomCallOptionsBuilder = RoomCallOptions.builder();
roomCallOptionsBuilder.setRecordingOptions(recordingOptions);
```

\
\
<a name="set-custom-data"></a>

## `setCustomData(customData)`

### Description

Setter for the `customData` field.

### Arguments

- `customData`: [`CustomData`](./CustomData) - Object containing custom additional information related to the outgoing
  call. Empty by default.

### Returns

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let roomCallOptionsBuilder = RoomCallOptions.builder();
roomCallOptionsBuilder.setCustomData({"city": "New York"});
```

\
\
<a name="set-auto-rejoin"></a>

## `setAutoRejoin(autoRejoin)`

### Description

Setter for the `autoRejoin` field.

### Arguments

- `autoRejoin`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -`true`
  if the call should initiate rejoining process when the connection is lost. If successful, the call will be rejoined in the
  state that it was in when rejoining was initiated. For example, if the call was muted and had no video at the moment 
  rejoining started, the rejoined call will have that same configuration. Disabled by default.

### Returns

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let roomCallOptionsBuilder = RoomCallOptions.builder();
roomCallOptionsBuilder.setAutoRejoin(true);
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
