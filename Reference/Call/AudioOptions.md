- [`static builder(): AudioOptionsBuilder`](#builder)
- [`audioFilter(): AudioFilter`](#audio-filter)
- [`audioQualityMode(): AudioQualityMode`](#audio-quality-mode)
- [`detectTalkingWhileMuted(): boolean`](#detect-talking-while-muted)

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
```

\
\
<a name="audio-filter"></a>

## `audioFilter()`

### Description

Getter for the `audioFilter` field.

### Arguments

- `none`

### Returns

- [`AudioFilter`](./AudioFilter) - Value of the `audioFilter` field representing an instance implementing the [`AudioFilter`](./AudioFilter) interface.

### Example

```javascript
let audioOptions = AudioOptions.builder().setAudioFilter(createAudioFilterImplementation()).build();
let audioFilter = audioOptions.audioFilter;
```

\
\
<a name="audio-quality-mode"></a>

## `audioQualityMode()`

### Description

Getter for the `audioQualityMode` field.

### Arguments

- `none`

### Returns

- [`AudioQualityMode`](./AudioQualityMode) - Enum value of the `audioQualityMode` field that represents how data 
  consumption affects audio quality.

### Example

```javascript
let audioOptions = AudioOptions.builder().setAudioQualityMode(AudioQualityMode.LOW_DATA).build();
let audioQualityMode = audioOptions.audioQualityMode;
```

\
\
<a name="detect-talking-while-muted"></a>

## `detectTalkingWhileMuted()`

### Description

Getter for the `detectTalkingWhileMuted` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Value of the 
`detectTalkingWhileMuted` field. If `true`, [`TALKING_WHILE_MUTED`](./CallsApiEvent#talking-while-muted) event will be
emitted when microphone activity is detected while the call is muted.

### Example

```javascript
let audioOptions = AudioOptions.builder().detectTalkingWhileMuted(true).build();
let audioQualityMode = audioOptions.talkingWhileMuted;
```
