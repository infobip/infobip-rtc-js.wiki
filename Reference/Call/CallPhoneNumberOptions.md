- [`static builder(): CallPhoneNumberOptionsBuilder`](#builder)
- [`from(): string`](#from)
- [`audio(): boolean`](#audio)
- [`recording(): RecordingOptions`](#recording)
\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of the `CallPhoneNumberOptions`.

### Arguments

- `none`

### Returns

- [`CallPhoneNumberOptionsBuilder`](./CallPhoneNumberOptionsBuilder) - Instance of the builder.

### Example

```javascript
let callPhoneNumberOptionsBuilder = CallPhoneNumberOptions.builder();
let callPhoneNumberOptions = callPhoneNumberOptionsBuilder.build();
```

\
\
<a name="from"></a>

## `from()`

### Descriptions

Getter for the `from` field.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Value of
  the `from` field indicating what phone number should be used when making the call.

### Example

```javascript
let callPhoneNumberOptions = CallPhoneNumberOptions.builder().setFrom('33712345678').build();
console.log(`Call from number ${callPhoneNumberOptions.from}`);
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
let callPhoneNumberOptions = CallPhoneNumberOptions.builder().setAudio(false).build();
console.log(`Call has local audio enabled ${callPhoneNumberOptions.audio()}`);
```

\
\
<a name="recording"></a>

## `recording()`

### Description

Getter for the `recording` field.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) -
Value of the `RecordingOptions` field indicating what recording configuration should be used for the call.

### Example

```javascript
let recordingOptions = RecordingOptions.builder().setAudio(true).build();
let callPhoneNumberOptions = CallPhoneNumberOptions.builder().setRecording(recordingOptions).build();
console.log(`Call audio stream will be recorded ${callPhoneNumberOptions.recording().audio()}`);
```
