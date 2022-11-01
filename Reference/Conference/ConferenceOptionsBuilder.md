- [`setAudio(_audio: boolean): ConferenceOptionsBuilder`](#set-audio)
- [`setVideo(_video: boolean): ConferenceOptionsBuilder`](#set-video)
- [`setAutoReconnect(_autoReconnect: boolean): ConferenceOptionsBuilder`](#set-auto-reconnect)
- [`build(): ConferenceOptions`](#build)
\
\
<a name="set-audio"></a>

## `setAudio(audio)`

### Description

Setter for the `audio` field.

### Arguments

- `audio`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
`true` if the local audio should be enabled. Enabled by default.
Note, access to the microphone will still be requested even if audio is `false`.

### Returns

- [`ConferenceOptionsBuilder`](./ConferenceOptionsBuilder) - Instance of the builder.

### Example

```javascript
let conferenceOptionsBuilder = ConferenceOptions.builder();
conferenceOptionsBuilder.setAudio(false);
```

\
\
<a name="set-video"></a>

## `setVideo(video)`

### Description

Setter for the `video` field.

### Arguments

- `video`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
`true` if the video should be enabled. Disabled by default.

### Returns

- [`ConferenceOptionsBuilder`](./ConferenceOptionsBuilder) - Instance of the builder.

### Example

```javascript
let conferenceOptionsBuilder = ConferenceOptions.builder();
conferenceOptionsBuilder.setVideo(false);
```

\
\
<a name="set-auto-reconnect"></a>

## `setAutoReconnect(autoReconnect)`

### Description

Setter for the `autoReconnect` field.

### Arguments

- `autoReconnect`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
`true` if the user should not be automatically reconnected to the conference room. Disabled by default.

### Returns

- [`ConferenceOptionsBuilder`](./ConferenceOptionsBuilder) - Instance of the builder.

### Example

```javascript
let conferenceOptionsBuilder = ConferenceOptions.builder();
conferenceOptionsBuilder.setAutoReconnect(true);
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `ConferenceOptions`.

### Arguments

- `none`

### Returns

- [`ConferenceOptions`](./ConferenceOptions) - Instance of the `ConferenceOptions`.

### Example

```javascript
let conferenceOptionsBuilder = ConferenceOptions.builder();
let conferenceOptions = conferenceOptionsBuilder.build();
```
