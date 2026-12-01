- [`static builder(): RoomCallOptionsBuilder`](#builder)
- [`audio(): boolean`](#audio)
- [`audioOptions(): AudioOptions`](#audio-options)
- [`video(): boolean`](#video)
- [`videoOptions(): VideoOptions`](#video-options)
- [`recordingOptions(): RoomCallRecordingOptions`](#recording-options)
- [`customData(): CustomData`](#custom-data)
- [`autoReconnect(): boolean`](#auto-reconnect)
- [`dataChannel(): boolean`](#data-channel)
- [`platformOptions(): PlatformOptions`](#platform-options)

\
\
<a id="builder"></a>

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
```

\
\
<a id="audio"></a>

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
let audio = roomCallOptions.audio;
```

\
\
<a id="audio-options"></a>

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
let roomCallOptions = RoomCallOptions.builder()
    .setAudioOptions(AudioOptions.builder().lowDataMode(true).build())
    .build();
let audioOptions = roomCallOptions.audioOptions;
```

\
\
<a id="video"></a>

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
let video = roomCallOptions.video;
```

\
\
<a id="video-options"></a>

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
let roomCallOptions = RoomCallOptions.builder()
    .setVideo(true)
    .setVideoOptions(VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build())
    .build();
let videoOptions = roomCallOptions.videoOptions;
```

\
\
<a id="recording-options"></a>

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

\
\
<a id="custom-data"></a>

## `customData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`CustomData`](./CustomData) - Value of the `customData` field that is defined as an object of key-value `string`
  pairs.

### Example

```javascript
let roomCallOptions = RoomCallOptions.builder().setCustomData({"city": "New York"}).build();
let customData = roomCallOptions.customData;
```

\
\
<a id="auto-reconnect"></a>

## `autoReconnect()`

### Description

Getter for the `autoReconnect` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Value of
  the `autoReconnect` field indicating whether the room call should initiate reconnecting process when connection
  is lost.

### Example

```javascript
let roomCallOptions = RoomCallOptions.builder().setAutoReconnect(true).build();
let isAutoReconnect = roomCallOptions.autoReconnect;
```

\
\
<a id="data-channel"></a>

## `dataChannel()`

### Description

Getter for the `dataChannel` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  Value of the `dataChannel` field indicating whether the data channel should be created for the room call.

### Example

```javascript
let roomCallOptions = RoomCallOptions.builder().setDataChannel(true).build();
let isDataChannel = roomCallOptions.dataChannel;
```

\
\
<a id="platform-options"></a>

## `platformOptions()`

### Description

Getter for the `platformOptions` field.

### Arguments

- `none`

### Returns

- [`PlatformOptions`](./PlatformOptions) - Value of the `platformOptions` field. For more details,
  see [documentation](https://www.infobip.com/docs/cpaas-x/application-and-entity-management).

### Example

```javascript
let roomCallOptions = RoomCallOptions.builder()
    .setPlatformOptions(PlatformOptions.builder()
        .setApplicationId("my-application-id")
        .setEntityId("my-entity-id")
        .build())
    .build();
let platformOptions = roomCallOptions.platformOptions;
```
