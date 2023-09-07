# `extends` [`RecordingOptions`](./RecordingOptions)

- [`constructor(type: ViberCallRecordingType)`](#constructor)

\
\
<a name="constructor"></a>

## `constructor(type)`

### Description

Creates a new instance of `ViberCallRecordingOptions`.

### Arguments

- `type`: [`ViberCallRecordingType`](./ViberCallRecordingType) - Optional string type literal representing recording
  type preference. Default value is `"UNDEFINED"`.

### Example

```javascript
let viberCallRecordingOptions = new ViberCallRecordingOptions("AUDIO");
```