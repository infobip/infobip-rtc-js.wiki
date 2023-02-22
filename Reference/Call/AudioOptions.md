- [`static builder(): AudioOptionsBuilder`](#builder)
- [`audioFilterFactory(): AudioFilterFactory`](#audio-filter-factory)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `AudioOptions`.

### Arguments

- `none`

### Returns

- [`AudioOptionsBuilder`](./AudioOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptionsBuilder = AudioOptions.builder();
let audioOptions = audioOptionsBuilder.build();
```

\
\
<a name="audio-filter-factory"></a>

## `audioFilterFactory()`

### Description

Getter for the `audioFilterFactory` field.

### Arguments

- `none`

### Returns

- [`AudioFilterFactory`](./AudioFilterFactory) - Value of the `audioFilterFactory` field representing a creator function
  which, when called, returns a new object instance implementing the [`AudioFilter`](./AudioFilter) interface.

### Example

```javascript
let audioOptions = AudioOptions.builder().setAudioFilterFactory(() => createAudioFilterImplementation()).build();

let createAudioFilter = audioOptions.audioFilterFactory;
let audioFilter = createAudioFilter();
```
