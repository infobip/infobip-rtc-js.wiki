# `extends` [`RecordingOptions`](./RecordingOptions)

- [`constructor(type: WebrtcCallRecordingType, videoRecordingQuality?: VideoRecordingQuality)`](#constructor)

\
\
<a id="constructor"></a>

## `constructor(type, videoRecordingQuality?)`

### Description

Creates a new instance of `WebrtcCallRecordingOptions`.

### Arguments

- `type`: [`WebrtcCallRecordingType`](./WebrtcCallRecordingType) - Optional `string` type literal representing recording
  type preference. Default value is [`"UNDEFINED"`](./RecordingType#undefined).
- `videoRecordingQuality`: [`VideoRecordingQuality`](./RecordingOptions#video-recording-quality) -
  Optional string value: `"HIGH"` or `"STANDARD"`.

### Example

```javascript
let webrtcCallRecordingOptions = new WebrtcCallRecordingOptions("AUDIO_AND_VIDEO", "HIGH");
```