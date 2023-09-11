# `extends` [`RecordingOptions`](./RecordingOptions)

- [`constructor(type: WebrtcCallRecordingType)`](#constructor)

\
\
<a name="constructor"></a>

## `constructor(type)`

### Description

Creates a new instance of `WebrtcCallRecordingOptions`.

### Arguments

- `type`: [`WebrtcCallRecordingType`](./WebrtcCallRecordingType) - Optional `string` type literal representing recording
  type preference. Default value is [`"UNDEFINED"`](./RecordingType#undefined).

### Example

```javascript
let webrtcCallRecordingOptions = new WebrtcCallRecordingOptions("AUDIO_AND_VIDEO");
```