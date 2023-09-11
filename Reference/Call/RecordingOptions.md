- [`constructor(recordingType: RecordingType)`](#constructor)
- [`recordingType(): RecordingType`](#recording-type)

\
\
<a name="constructor"></a>

## `constructor(recordingType)`

### Description

Creates a new instance of `RecordingOptions`.

### Arguments

- `recordingType`: [`RecordingType`](./RecordingType) - Optional `string` type literal representing recording type
  preference. Default value is [`"UNDEFINED"`](./RecordingType#undefined).

### Example

```javascript
let recordingOptions = new RecordingOptions("AUDIO_AND_VIDEO");
```

\
\
<a name="recording-type"></a>

## `recordingType()`

### Description

Getter for the `recordingType` field.

### Arguments

- `none`

### Returns

- [`RecordingType`](./RecordingType) - Value of the `recordingType` field representing recording type preference.

### Example

```javascript
let recordingOptions = new RecordingOptions("AUDIO_AND_VIDEO");
let recordingType = recordingOptions.recordingType;
```