- [`setVideo(_video: boolean): RecordingOptionsBuilder`](#set-video)
- [`setAudio(_audio: boolean): RecordingOptionsBuilder`](#set-audio)
- [`build(): RecordingOptions`](#build)
\
\
<a name="set-video"></a>

## `setVideo(video)`

### Description

Setter for the `video` field.

### Arguments

- `video`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
`true` if video should be recorded. `false` by default.

### Returns

- [`RecordingOptionsBuilder`](./RecordingOptionsBuilder) - Instance of the builder.

### Example

```javascript
let recordingOptionsBuilder = RecordingOptions.builder();
recordingOptionsBuilder.setVideo(true);
```

\
\
<a name="set-audio"></a>

## `setAudio(audio)`

### Description

Setter for the `audio` field.

### Arguments

- `audio`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
`true` if audio should be recorded. `false` by default.

### Returns

- [`RecordingOptionsBuilder`](./RecordingOptionsBuilder) - Instance of the builder.

### Example

```javascript
let recordingOptionsBuilder = RecordingOptions.builder();
recordingOptionsBuilder.setAudio(false);
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `RecordingOptions`.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) - Instance of the `RecordingOptions`.

### Example

```javascript
let recordingOptionsBuilder = RecordingOptions.builder();
let recordingOptions = recordingOptionsBuilder.build();
```
