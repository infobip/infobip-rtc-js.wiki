# `extends` [`RecordingOptions`](./RecordingOptions)

- [`constructor(type: WhatsAppCallRecordingType)`](#constructor)

\
\
<a id="constructor"></a>

## `constructor(type)`

### Description

Creates a new instance of `WhatsAppCallRecordingOptions`.

### Arguments

- `type`: [`WhatsAppCallRecordingType`](./WhatsAppCallRecordingType) - Optional `string` type literal representing
  recording type preference. Default value is [`"UNDEFINED"`](./RecordingType#undefined).

### Example

```javascript
let whatsAppCallRecordingOptions = new WhatsAppCallRecordingOptions("AUDIO");
```
