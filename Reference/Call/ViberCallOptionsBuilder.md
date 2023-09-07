- [`setAudio(audio: boolean): ViberCallOptionsBuilder`](#set-audio)
- [`setAudioOptions(audioOptions: AudioOptions): ViberCallOptionsBuilder`](#set-audio-options)
- [`setRecordingOptions(recordingOptions: ViberCallRecordingOptions): ViberCallOptionsBuilder`](#set-recording-options)
- [`build(): WebrtcCallOptions`](#build)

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

- [`ViberCallOptionsBuilder`](./ViberCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let viberCallOptionsBuilder = ViberCallOptions.builder();
viberCallOptionsBuilder.setAudio(false);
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

- [`ViberCallOptionsBuilder`](./ViberCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptions = AudioOptions.builder().setAudioFilter(audioFilterObject).build()
let viberCallOptionsBuilder = ViberCallOptions.builder();
viberCallOptionsBuilder.setAudioOptions(audioOptions);
```

\
\
<a name="set-recording-options"></a>

## `setRecordingOptions(recordingOptions)`

### Description

Setter for the `recordingOptions` field.

### Arguments

- `recordingOptions`: [`ViberCallRecordingOptions`](./ViberCallRecordingOptions) - Recording configuration to be used
  for the call.

### Returns

- [`ViberCallOptionsBuilder`](./ViberCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let recordingOptions = new ViberCallRecordingOptions("AUDIO_AND_VIDEO");
let viberCallOptionsBuilder = ViberCallOptions.builder();
viberCallOptionsBuilder.setRecordingOptions(recordingOptions);
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `ViberCallOptions`.

### Arguments

- `none`

### Returns

- [`ViberCallOptions`](./ViberCallOptions) - Instance of the `ViberCallOptions`.

### Example

```javascript
let viberCallOptionsBuilder = ViberCallOptions.builder();
let viberCallOptions = viberCallOptionsBuilder.build();
```
