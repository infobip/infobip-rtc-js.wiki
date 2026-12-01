- [`setAudio(audio: boolean): RoomCallOptionsBuilder`](#set-audio)
- [`setAudioOptions(audioOptions: AudioOptions): RoomCallOptionsBuilder`](#set-audio-options)
- [`setVideo(video: boolean): RoomCallOptionsBuilder`](#set-video)
- [`setVideoOptions(videoOptions: VideoOptions): RoomCallOptionsBuilder`](#set-video-options)
- [`setRecordingOptions(recordingOptions: RoomCallRecordingOptions): RoomCallOptionsBuilder`](#set-recording-options)
- [`setCustomData(customData: CustomData): RoomCallOptionsBuilder`](#set-custom-data)
- [`setAutoReconnect(autoReconnect: boolean): RoomCallOptionsBuilder`](#set-auto-reconnect)
- [`setDataChannel(dataChannel: boolean): RoomCallOptionsBuilder`](#set-data-channel)
- [`setPlatformOptions(platformOptions: PlatformOptions): RoomCallOptionsBuilder`](#set-platform-options)
- [`build(): RoomCallOptions`](#build)

\
\
<a id="set-audio"></a>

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
<a id="set-audio-options"></a>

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
<a id="set-video"></a>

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
<a id="set-video-options"></a>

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
<a id="set-recording-options"></a>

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
<a id="set-custom-data"></a>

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
<a id="set-auto-reconnect"></a>

## `setAutoReconnect(autoReconnect)`

### Description

Setter for the `autoReconnect` field.

### Arguments

- `autoReconnect`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -`true`
  if the call should reconnect in case of connection loss. Disabled by default.

### Returns

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let roomCallOptionsBuilder = RoomCallOptions.builder();
roomCallOptionsBuilder.setAutoReconnect(true);
```

\
\
<a id="set-data-channel"></a>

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
<a id="set-platform-options"></a>

## `setPlatformOptions(platformOptions)`

### Description

Setter for the `platformOptions` field.

### Arguments

- `platformOptions`: [`PlatformOptions`](./PlatformOptions) - Configuration of
  the [application and entity](https://www.infobip.com/docs/cpaas-x/application-and-entity-management) that the call
  should be associated with.

### Returns

- [`RoomCallOptionsBuilder`](./RoomCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let roomCallOptionsBuilder = RoomCallOptions.builder();
roomCallOptionsBuilder.setPlatformOptions(PlatformOptions.builder()
        .setApplicationId("my-application-id")
        .setEntityId("my-entity-id")
        .build());
```

\
\
<a id="build"></a>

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
