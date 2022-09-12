- [`static builder(): ConferenceOptionsBuilder`](#builder)
- [`audio(): boolean`](#audio)
- [`video(): boolean`](#video)
- [`autoReconnect(): boolean`](#auto-reconnect)
\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `ConferenceOptions`.

### Arguments

- `none`

### Returns

- [`ConferenceOptionsBuilder`](./ConferenceOptionsBuilder) - Instance of the builder.

### Example

```javascript
let conferenceOptionsBuilder = ConferenceOptions.builder();
let conferenceOptions = conferenceOptionsBuilder.build();
```

\
\
<a name="audio"></a>

## `audio()`

### Description

Getter for the `audio` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
Value of the `audio` field.

### Example

```javascript
let conferenceOptions = ConferenceOptions.builder().setAudio(false).build();
console.log(`Conference call when audio is: ${conferenceOptions.audio()}`);
```

\
\
<a name="video"></a>

## `video()`

### Description

Getter for the `video` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
Value of the `video` field.

### Example

```javascript
let conferenceOptions = ConferenceOptions.builder().setAudio(false).setVideo(false).build();
console.log(`Conference call when video is: ${conferenceOptions.video()}`);
```

\
\
<a name="auto-reconnect"></a>

## `autoReconnect()`

### Description

Getter for the `autoReconnect` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
Value of the `autoReconnect` field.

### Example

```javascript
let conferenceOptions = ConferenceOptions.builder().setAutoReconnect(false).build();
console.log(`Conference call when autoReconnect is: ${conferenceOptions.autoReconnect()}`);
```
