# `extends` [`RecordingOptions`](./RecordingOptions)

- [`constructor(type: RoomCallRecordingType, videoRecordingQuality?: VideoRecordingQuality)`](#constructor)

\
\
<a id="constructor"></a>

## `constructor(type, videoRecordingQuality?)`

### Description

Creates a new instance of `RoomCallRecordingOptions`.

### Arguments

- `type`: [`RoomCallRecordingType`](./RoomCallRecordingType) - Optional `string` type literal representing recording
  type preference. Default value is [`"UNDEFINED"`](./RecordingType#undefined).
- `videoRecordingQuality`: [`VideoRecordingQuality`](./RecordingOptions#video-recording-quality) -
  Optional string value: `"HIGH"` or `"STANDARD"`.

### Example

```javascript
let roomCallRecordingOptions = new RoomCallRecordingOptions("AUDIO_AND_VIDEO", "HIGH");
```