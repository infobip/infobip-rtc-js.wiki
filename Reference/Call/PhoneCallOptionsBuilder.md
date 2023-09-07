- [`setFrom(from: string): PhoneCallOptionsBuilder`](#set-from)
- [`setAudio(audio: boolean): PhoneCallOptionsBuilder`](#set-audio)
- [`setAudioOptions(audioOptions: AudioOptions): PhoneCallOptionsBuilder`](#set-audio-options)
- [`setRecordingOptions(recordingOptions: PhoneCallRecordingOptions): PhoneCallOptionsBuilder`](#set-recording-options)
- [`build(): WebrtcCallOptions`](#build)

\
\
<a name="set-from"></a>

## `setFrom(from)`

### Description

Setter for the `from` field.

### Arguments

- `from`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Phone number used when making the call.

### Returns

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setFrom("33712345678");
```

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

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setAudio(false);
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

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptions = AudioOptions.builder().setAudioFilter(audioFilterObject).build()
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setAudioOptions(audioOptions);
```

\
\
<a name="set-recording-options"></a>

## `setRecordingOptions(recordingOptions)`

### Description

Setter for the `recordingOptions` field.

### Arguments

- `recordingOptions`: [`PhoneCallRecordingOptions`](./PhoneCallRecordingOptions) - Recording configuration to be used
  for the call.

### Returns

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let recordingOptions = new PhoneCallRecordingOptions("AUDIO_AND_VIDEO");
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setRecordingOptions(recordingOptions);
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `PhoneCallOptions`.

### Arguments

- `none`

### Returns

- [`PhoneCallOptions`](./PhoneCallOptions) - Instance of the `PhoneCallOptions`.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
let phoneCallOptions = phoneCallOptionsBuilder.build();
```
