# `extends` [`RecordingOptions`](./RecordingOptions)

- [`constructor(type: PhoneCallRecordingType)`](#constructor)

\
\
<a name="constructor"></a>

## `constructor(type)`

### Description

Creates a new instance of `PhoneCallRecordingOptions`.

### Arguments

- `type`: [`PhoneCallRecordingType`](./PhoneCallRecordingType) - Optional `string` type literal representing recording
  type preference. Default value is [`"UNDEFINED"`](./RecordingType#undefined).

### Example

```javascript
let phoneCallRecordingOptions = new PhoneCallRecordingOptions("AUDIO");
```