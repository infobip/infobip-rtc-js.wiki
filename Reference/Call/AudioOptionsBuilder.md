- [`setAudioFilter(audioFilter: AudioFilter): AudioOptionsBuilder`](#set-audio-filter)
- [`setDetectTalkingWhileMuted(shouldDetect: boolean): AudioOptionsBuilder`](#set-detect-talking-while-muted)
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
<a name="set-detect-talking-while-muted"></a>

## `setDetectTalkingWhileMuted(shouldDetect)`

### Description

Setter for the `detectTalkingWhileMuted` field.

### Arguments

- `shouldDetect`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - 
Flag indicating whether microphone activity will be monitored while call is muted in order to emit 
[`TALKING_WHILE_MUTED`](./CallsApiEvent#talking-while-muted) event.

### Returns

- [`AudioOptionsBuilder`](./AudioOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptionsBuilder = AudioOptions.builder();
audioOptionsBuilder.setDetectTalkingWhileMuted(true);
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
