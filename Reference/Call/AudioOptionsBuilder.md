- [`setAudioFilter(audioFilter: AudioFilter): AudioOptionsBuilder`](#set-audio-filter)
- [`build(): AudioOptions`](#build)

\
\
<a name="set-audio-filter"></a>

## `setAudioFilter(audioFilter)`

### Description

Setter for the `audioFilter` field.

### Arguments

- `audioFilter`: [`AudioFilter`](./AudioFilter) - An object instance implementing the [`AudioFilter`](./AudioFilter) interface.

### Returns

- [`AudioOptionsBuilder`](./AudioOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptionsBuilder = AudioOptions.builder();
audioOptionsBuilder.setAudioFilter(createAudioFilterImplementation());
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
