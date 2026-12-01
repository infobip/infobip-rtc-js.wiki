- [`setAudio(audio: boolean): WebrtcCallOptionsBuilder`](#set-audio)
- [`setAudioOptions(audioOptions: AudioOptions): WebrtcCallOptionsBuilder`](#set-audio-options)
- [`setVideo(video: boolean): WebrtcCallOptionsBuilder`](#set-video)
- [`setVideoOptions(videoOptions: VideoOptions): WebrtcCallOptionsBuilder`](#set-video-options)
- [`setRecordingOptions(recordingOptions: WebrtcCallRecordingOptions): WebrtcCallOptionsBuilder`](#set-recording-options)
- [`setCustomData(customData: CustomData): WebrtcCallOptionsBuilder`](#set-custom-data)
- [`setDataChannel(dataChannel: boolean): WebrtcCallOptionsBuilder`](#set-data-channel)
- [`setAutoReconnect(autoReconnect: boolean): WebrtcCallOptionsBuilder`](#set-auto-reconnect)
- [`setPlatformOptions(platformOptions: PlatformOptions): WebrtcCallOptionsBuilder`](#set-platform-options)
- [`build(): WebrtcCallOptions`](#build)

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

- [`WebrtcCallOptionsBuilder`](./WebrtcCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
webrtcCallOptionsBuilder.setAudio(false);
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

- [`WebrtcCallOptionsBuilder`](./WebrtcCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptions = AudioOptions.builder().lowDataMode(true).build();
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
webrtcCallOptionsBuilder.setAudioOptions(audioOptions);
```

\
\
<a id="set-video"></a>

## `setVideo(video)`

### Description

Setter for the `video` field.

### Arguments

- `video`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - `true`
  if the video should be enabled. Disabled by default.

### Returns

- [`WebrtcCallOptionsBuilder`](./WebrtcCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
webrtcCallOptionsBuilder.setVideo(true);
```

\
\
<a id="set-video-options"></a>

## `setVideoOptions(videoOptions)`

### Description

Setter for the `videoOptions` field.

### Arguments

- `videoOptions`: [`VideoOptions`](./VideoOptions) - Configuration used for the local video in the call.

### Returns

- [`WebrtcCallOptionsBuilder`](./WebrtcCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build()
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
webrtcCallOptionsBuilder.setVideoOptions(videoOptions);
```

\
\
<a id="set-recording-options"></a>

## `setRecordingOptions(recordingOptions)`

### Description

Setter for the `recordingOptions` field.

### Arguments

- `recordingOptions`: [`WebrtcCallRecordingOptions`](./WebrtcCallRecordingOptions) - Recording configuration to be used
  for the call.

### Returns

- [`WebrtcCallOptionsBuilder`](./WebrtcCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let recordingOptions = new WebrtcCallRecordingOptions("AUDIO_AND_VIDEO");
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
webrtcCallOptionsBuilder.setRecordingOptions(recordingOptions);
```

\
\
<a id="set-custom-data"></a>

## `setCustomData(customData)`

### Description

Setter for the `customData` field.

### Arguments

- `customData`: [`CustomData`](./CustomData) - Object containing custom additional information. Empty by default. This
  object will be forwarded to the other peer in the incoming call event.

### Returns

- [`WebrtcCallOptionsBuilder`](./WebrtcCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
webrtcCallOptionsBuilder.setCustomData({"city": "New York"});
```

\
\
<a id="set-data-channel"></a>

## `setDataChannel(dataChannel)`

### Description

Setter for the `dataChannel` field.

### Arguments

- `dataChannel`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  `true` if the data channel should be created for the call. Disabled by default.

### Returns

- [`WebrtcCallOptionsBuilder`](./WebrtcCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
webrtcCallOptionsBuilder.setDataChannel(true);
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

- [`WebrtcCallOptionsBuilder`](./WebrtcCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
webrtcCallOptionsBuilder.setAutoReconnect(true);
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

- [`WebrtcCallOptionsBuilder`](./WebrtcCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
webrtcCallOptionsBuilder.setPlatformOptions(PlatformOptions.builder()
        .setApplicationId("my-application-id")
        .setEntityId("my-entity-id")
        .build());
```

\
\
<a id="build"></a>

## `build()`

### Description

Builds a new instance of the `WebrtcCallOptions`.

### Arguments

- `none`

### Returns

- [`WebrtcCallOptions`](./WebrtcCallOptions) - Instance of the `WebrtcCallOptions`.

### Example

```javascript
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
let webrtcCallOptions = webrtcCallOptionsBuilder.build();
```
