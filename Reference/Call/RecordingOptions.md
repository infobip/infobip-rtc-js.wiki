- [`constructor(recordingType: RecordingType)`](#constructor)
- [`recordingType(): RecordingType`](#recording-type)
- [`videoRecordingQuality?: VideoRecordingQuality`](#video-recording-quality)

\
\
<a id="constructor"></a>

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
<a id="recording-type"></a>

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

\
\
<a id="video-recording-quality"></a>

## Video Recording Quality

The optional `videoRecordingQuality` argument selects video recording quality. If omitted, the SDK
sends no quality override; the platform uses its configured or default quality. Set it with
[`WebrtcCallRecordingOptions`](./WebrtcCallRecordingOptions) or
[`RoomCallRecordingOptions`](./RoomCallRecordingOptions).