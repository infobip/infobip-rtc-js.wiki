- [`audio(): boolean`](#audio)
- [`audioOptions(): AudioOptions`](#audio-options)
- [`recordingOptions(): RecordingOptions`](#recording-options)
- [`customData(): CustomData`](#custom-data)
- [`autoReconnect(): boolean`](#auto-reconnect)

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
let phoneCallOptionsBuilder = PhoneCallOptions.builder().setAudio(false).build();
let audio = phoneCallOptionsBuilder.audio;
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
let phoneCallOptionsBuilder = PhoneCallOptions.builder()
    .setAudioOptions(AudioOptions.builder().lowDataMode(true).build())
    .build();
let audioOptions = phoneCallOptionsBuilder.audioOptions;
```

\
\
<a name="recording-options"></a>

## `recordingOptions()`

### Description

Getter for the `recordingOptions` field.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) - Value of the `recordingOptions` field representing the recording
  configuration to be used for the call.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder()
    .setRecordingOptions(new PhoneCallRecordingOptions('AUDIO'))
    .build();
let recordingOptions = phoneCallOptionsBuilder.recordingOptions;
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

- [`CustomData`](./CustomData) - Value of the `customData` field that is defined as an object of key-value `string`
  pairs.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder().setCustomData({'city': 'New York'}).build();
let customData = phoneCallOptionsBuilder.customData;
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
let phoneCallOptionsBuilder = PhoneCallOptions.builder().setAutoReconnect(true).build();
let isReconnectEnabled = phoneCallOptionsBuilder.autoReconnect;
```
