- [`setAudio(_audio: boolean): ApplicationCallOptionsBuilder`](#set-audio)
- [`setAudioOptions(_audioOptions: AudioOptions): ApplicationCallOptionsBuilder`](#set-video-options)
- [`setVideo(_video: boolean): ApplicationCallOptionsBuilder`](#set-video)
- [`setVideoOptions(_videoOptions: VideoOptions): ApplicationCallOptionsBuilder`](#set-video-options)
- [`setCustomData(_customData: CustomData): ApplicationCallOptionsBuilder`](#set-custom-data)
- [`setDataChannel(_dataChannel: boolean): ApplicationCallOptionsBuilder`](#set-data-channel)
- [`setPlatformOptions(_platformOptions: PlatformOptions): ApplicationCallOptionsBuilder`](#set-platform-options)
- [`setAutoReconnect(autoReconnect: boolean): ApplicationCallOptionsBuilder`](#set-auto-reconnect)
- [`build(): ApplicationCallOptions`](#build)

\
\
<a name="set-audio"></a>

## `setAudio(audio)`

### Description

Setter for the `audio` field.

### Arguments

- `audio`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -`true`
  if the local audio should be enabled. Enabled by default. Note, access to the microphone will still be requested even
  if audio is `false`.

### Returns

- [`ApplicationCallOptionsBuilder`](./ApplicationCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let applicationCallOptionsBuilder = ApplicationCallOptions.builder();
applicationCallOptionsBuilder.setAudio(false);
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

- [`ApplicationCallOptionsBuilder`](./ApplicationCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptions = AudioOptions.builder().lowDataMode(true).build();
let applicationCallOptionsBuilder = ApplicationCallOptions.builder();
applicationCallOptionsBuilder.setAudioOptions(audioOptions);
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

- [`ApplicationCallOptionsBuilder`](./ApplicationCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let applicationCallOptionsBuilder = ApplicationCallOptions.builder();
applicationCallOptionsBuilder.setVideo(true);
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

- [`ApplicationCallOptionsBuilder`](./ApplicationCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build()
let applicationCallOptionsBuilder = ApplicationCallOptions.builder();
applicationCallOptionsBuilder.setVideoOptions(videoOptions);
```

\
\
<a name="set-custom-data"></a>

## `setCustomData(customData)`

### Description

Setter for the `customData` field.

### Arguments

- `customData`: [`CustomData`](./CustomData) - Object containing custom additional information. Empty by default. This
  object will be forwarded to the backend application.

### Returns

- [`ApplicationCallOptionsBuilder`](./ApplicationCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let applicationCallOptionsBuilder = ApplicationCallOptions.builder();
applicationCallOptionsBuilder.setCustomData({'city': 'New York'});
```

\
\
<a name="set-data-channel"></a>

## `setDataChannel(dataChannel)`

### Description

Setter for the `dataChannel` field.

### Arguments

- `dataChannel`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  `true` if the data channel should be created for the call. Disabled by default.

### Returns

- [`ApplicationCallOptionsBuilder`](./ApplicationCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let applicationCallOptionsBuilder = ApplicationCallOptions.builder();
applicationCallOptionsBuilder.setDataChannel(true);
```

\
\
<a name="set-platform-options"></a>

## `setPlatformOptions(platformOptions)`

### Description

Setter for the `platformOptions` field.

### Arguments

- `platformOptions`: [`PlatformOptions`](./PlatformOptions) - Configuration of
  the [application and entity](https://www.infobip.com/docs/cpaas-x/application-and-entity-management) that the call
  should be associated with.

### Returns

- [`ApplicationCallOptionsBuilder`](./ApplicationCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let applicationCallOptionsBuilder = ApplicationCallOptions.builder();
applicationCallOptionsBuilder.setPlatformOptions(PlatformOptions.builder()
        .setApplicationId("my-application-id")
        .setEntityId("my-entity-id")
        .build());
```

\
\
<a name="set-auto-reconnect"></a>

## `setAutoReconnect(autoReconnect)`

### Description

Setter for the `autoReconnect` field.

### Arguments

- `autoReconnect`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -`true`
  if the call should reconnect in case of connection loss. Disabled by default.

### Returns

- [`ApplicationCallOptionsBuilder`](./ApplicationCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let applicationCallOptionsBuilder = ApplicationCallOptions.builder();
applicationCallOptionsBuilder.setAutoReconnect(true);
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `ApplicationCallOptions`.

### Arguments

- `none`

### Returns

- [`ApplicationCallOptions`](./ApplicationCallOptions) - Instance of the `ApplicationCallOptions`.

### Example

```javascript
let applicationCallOptionsBuilder = ApplicationCallOptions.builder();
let applicationCallOptions = applicationCallOptionsBuilder.build();
```
