- [`setFrom(_from: string): CallPhoneNumberOptionsBuilder`](#set-from)
- [`setAudio(audio: boolean): CallPhoneNumberOptionsBuilder`](#set-audio)
- [`setRecording(recording: RecordingOptions): CallPhoneNumberOptionsBuilder`](#set-recording)
- [`build(): CallPhoneNumberOptions`](#build)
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

- [`CallPhoneNumberOptionsBuilder`](./CallPhoneNumberOptionsBuilder) - Instance of the builder.

### Example

```javascript
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
callPhoneNumberOptionsBuilder.setFrom('33712345678');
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

### Returns

- [`CallPhoneNumberOptionsBuilder`](./CallPhoneNumberOptionsBuilder) - Instance of the builder.

### Example

```javascript
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
callPhoneNumberOptionsBuilder.setAudio(false);
```

\
\
<a name="set-recording"></a>

## `setRecording(recording)`

### Description

Setter for the `recording` field.

### Arguments

- `recording`: [`RecordingOptions`](./RecordingOptions) - Recording configuration that should be used for the call.

### Returns

- [`CallPhoneNumberOptionsBuilder`](./CallPhoneNumberOptionsBuilder) - Instance of the builder.

### Example

```javascript
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
callPhoneNumberOptionsBuilder.setRecording(RecordingOptions.builder().setAudio(true).build());
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `CallPhoneNumberOptions`.

### Arguments

- `none`

### Returns

- [`CallPhoneNumberOptions`](./CallPhoneNumberOptions) - Instance of the `CallPhoneNumberOptions`.

### Example

```javascript
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
let callPhoneNumberOptions = callPhoneNumberOptionsBuilder.build();
```
