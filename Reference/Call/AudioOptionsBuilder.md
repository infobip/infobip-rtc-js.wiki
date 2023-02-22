- [`setAudioFilterFactory(audioFilterFactory: AudioFilterFactory): AudioOptionsBuilder`](#set-audio-filter-factory)
- [`build(): AudioOptions`](#build)

\
\
<a name="set-audio-filter"></a>

## `setAudioFilterFactory(audioFilterFactory)`

### Description

Setter for the `audioFilterFactory` field.

### Arguments

- `audioFilterFactory`: [`AudioFilterFactory`](./AudioFilterFactory) - Creator function which,
  when called, returns a new object instance implementing the [`AudioFilter`](./AudioFilter) interface.

### Returns

- [`AudioOptionsBuilder`](./AudioOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptionsBuilder = AudioOptions.builder();
audioOptionsBuilder.setAudioFilterFactory(() => createAudioFilterImplementation());
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `AudioOptions`.

### Arguments

- `none`

### Returns

- [`AudioOptions`](./AudioOptions) - Instance of the `AudioOptions`.

### Example

```javascript
let audioOptionsBuilder = AudioOptions.builder();
let audioOptions = audioOptionsBuilder.build();
```
