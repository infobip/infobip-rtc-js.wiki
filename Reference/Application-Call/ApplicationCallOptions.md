- [`static builder(): ApplicationCallOptionsBuilder`](#builder)
- [`audio(): boolean`](#audio)
- [`video(): boolean`](#video)
- [`audioOptions(): AudioOptions`](#audio-options)
- [`videoOptions(): VideoOptions`](#video-options)
- [`customData(): CustomData`](#custom-data)
- [`dataChannel(): boolean`](#data-channel)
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
let applicationCallOptions = applicationCallOptionsBuilder.build();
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
let applicationCallOptions = ApplicationCallOptions.builder().setAudio(false).build();
console.log(`Call with muted audio: ${applicationCallOptions.audio}`);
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
let applicationCallOptions = ApplicationCallOptions.builder().setVideo(true).build();
console.log(`Call with video: ${applicationCallOptions.video}`);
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

- [`AudioOptions`](./AudioOptions) - Value of the `AudioOptions` field indicating what configuration should be used for
  the audio.

### Example

```javascript
let audioOptions = AudioOptions.builder().setAudio(true).build();
let applicationCallOptions = ApplicationCallOptions.builder().setAudioOptions(audioOptions).build();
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
let applicationCallOptions = ApplicationCallOptions.builder().setVideo(true).setVideoOptions(videoOptions).build();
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

- [`CustomData`](./CustomData) - Value of the `customData` field, defined as an object of key-value string pairs, containing custom additional information.

### Example

```javascript
let applicationCallOptions = ApplicationCallOptions.builder().setCustomData({"city": "New York"}).build();
console.log(`Call with customData options: ${JSON.stringify(applicationCallOptions.customData)}`);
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
console.log(`Call with data channel: ${applicationCallOptions.dataChannel}`);
```
