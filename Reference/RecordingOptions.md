- [`static builder(): RecordingOptionsBuilder`](#builder)
- [`audio(): boolean`](#audio)
- [`video(): boolean`](#video)
\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `RecordingOptions`.

### Arguments

- `none`

### Returns

- [`RecordingOptionsBuilder`](./RecordingOptionsBuilder) - Instance of the builder.

### Example

```javascript
let recordingOptionsBuilder = RecordingOptions.builder();
let recordingOptions = recordingOptionsBuilder.build();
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
Value of the `audio` field. `true` if audio stream should be recorded, otherwise `false`.

### Example

```javascript
let recordingOptions = RecordingOptions.builder().setAudio(true).build();
console.log(`Audio stream is being recorded: ${recordingOptions.audio}`);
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
Value of the `video` field. `true` if video stream should be recorded, otherwise `false`.

### Example

```javascript
let recordingOptions = RecordingOptions.builder().setVideo(true).build();
console.log(`Video stream is being recorded: ${recordingOptions.video}`);
```
