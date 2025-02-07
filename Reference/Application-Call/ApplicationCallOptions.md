- [`static builder(): ApplicationCallOptionsBuilder`](#builder)
- [`audio(): boolean`](#audio)
- [`video(): boolean`](#video)
- [`audioOptions(): AudioOptions`](#audio-options)
- [`videoOptions(): VideoOptions`](#video-options)
- [`customData(): CustomData`](#custom-data)
- [`dataChannel(): boolean`](#data-channel)
- [`platformOptions(): PlatformOptions`](#platform-options)
- [`autoReconnect(): boolean`](#auto-reconnect)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `ApplicationCallOptions`.

### Arguments

- `none`

### Returns

- [`ApplicationCallOptionsBuilder`](./ApplicationCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let applicationCallOptionsBuilder = ApplicationCallOptions.builder();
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
let applicationCallOptions = ApplicationCallOptions.builder().setAudio(false).build();
let audio = applicationCallOptions.audio;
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
let applicationCallOptions = ApplicationCallOptions.builder().setVideo(true).build();
let video = applicationCallOptions.video;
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
let applicationCallOptions = ApplicationCallOptions.builder()
    .setAudioOptions(AudioOptions.builder().setLowDataMode(true).build())
    .build();
let audioOptions = applicationCallOptions.audioOptions;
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
let applicationCallOptions = ApplicationCallOptions.builder()
    .setVideo(true)
    .setVideoOptions(VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build())
    .build();
let videoOptions = applicationCallOptions.videoOptions;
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

- [`CustomData`](./CustomData) - Value of the `customData` field, defined as an object of key-value `string` pairs,
  containing custom additional information.

### Example

```javascript
let applicationCallOptions = ApplicationCallOptions.builder().setCustomData({'city': 'New York'}).build();
let customData = applicationCallOptions.customData;
```

\
\
<a name="data-channel"></a>

## `dataChannel()`

### Description

Getter for the `dataChannel` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  Value of the `dataChannel` field indicating whether the data channel should be created for the call.

### Example

```javascript
let applicationCallOptions = ApplicationCallOptions.builder().setDataChannel(true).build();
let dataChannel = applicationCallOptions.dataChannel
```

\
\
<a name="platform-options"></a>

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
let applicationCallOptions = ApplicationCallOptions.builder()
        .setPlatformOptions(PlatformOptions.builder()
                .setApplicationId("my-application-id")
                .setEntityId("my-entity-id")
                .build())
        .build();
let platformOptions = applicationCallOptions.platformOptions
```

\
\
<a name="auto-reconnect"></a>

## `autoReconnect()`

### Description

Getter for the `autoReconnect` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  Value of the `autoReconnect` field indicating whether reconnect is enabled for this call.

### Example

```javascript
let applicationCallOptions = ApplicationCallOptions.builder().setAutoReconnect(true).build();
let isReconnectEnabled = applicationCallOptions.autoReconnect;
```
