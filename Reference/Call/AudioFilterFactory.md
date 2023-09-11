<a name="audio-filter-factory"></a>

## `type AudioFilterFactory = () => AudioFilter`

### Description

Creator function which, when called, returns a new object instance implementing the [`AudioFilter`](./AudioFilter)
interface.

### Arguments

- `none`

### Returns

- [`AudioFilter`](./AudioFilter) - Instance of `AudioFilter` interface.

### Example

```javascript
let audioFilterFactory = () => createAudioFilterImplementation();
let audioFilter = audioFilterFactory();
```