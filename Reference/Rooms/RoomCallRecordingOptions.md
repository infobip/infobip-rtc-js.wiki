# `extends` [`RecordingOptions`](./RecordingOptions)

- [`constructor(type: RoomCallRecordingType)`](#constructor)

\
\
<a name="constructor"></a>

## `constructor(type)`

### Description

Creates a new instance of `RoomCallRecordingOptions`.

### Arguments

- `type`: [`RoomCallRecordingType`](./RoomCallRecordingType) - Optional `string` type literal representing recording
  type preference. Default value is [`"UNDEFINED"`](./RecordingType#undefined).

### Example

```javascript
let roomCallRecordingOptions = new RoomCallRecordingOptions("AUDIO_AND_VIDEO");
```