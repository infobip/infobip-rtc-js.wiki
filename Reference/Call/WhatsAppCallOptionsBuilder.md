- [`setAudio(audio: boolean): WhatsAppCallOptionsBuilder`](#set-audio)
- [`setAudioOptions(audioOptions: AudioOptions): WhatsAppCallOptionsBuilder`](#set-audio-options)
- [`setRecordingOptions(recordingOptions: WhatsAppCallRecordingOptions): WhatsAppCallOptionsBuilder`](#set-recording-options)
- [`setCustomData(customData: CustomData): WhatsAppCallOptionsBuilder`](#set-custom-data)
- [`setAutoReconnect(autoReconnect): WhatsAppCallOptionsBuilder`](#set-auto-reconnect)
- [`setPlatformOptions(platformOptions: PlatformOptions): WhatsAppCallOptionsBuilder`](#set-platform-options)
- [`build(): WhatsAppCallOptions`](#build)

\
\
<a id="set-audio"></a>

## `setAudio(audio)`

### Description

Setter for the `audio` field.

### Arguments

- `audio`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -`true`
  if the local audio should be enabled. Enabled by default. Note, access to the microphone will still be requested even
  if audio is `false`.

### Returns

- [`WhatsAppCallOptionsBuilder`](./WhatsAppCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder();
whatsAppCallOptionsBuilder.setAudio(false);
```

\
\
<a id="set-audio-options"></a>

## `setAudioOptions(audioOptions)`

### Description

Setter for the `audioOptions` field.

### Arguments

- `audioOptions`: [`AudioOptions`](./AudioOptions) - Configuration used for the audio in the call.

### Returns

- [`WhatsAppCallOptionsBuilder`](./WhatsAppCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptions = AudioOptions.builder().lowDataMode(true).build();
let whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder();
whatsAppCallOptionsBuilder.setAudioOptions(audioOptions);
```

\
\
<a id="set-recording-options"></a>

## `setRecordingOptions(recordingOptions)`

### Description

Setter for the `recordingOptions` field.

### Arguments

- `recordingOptions`: [`WhatsAppCallRecordingOptions`](./WhatsAppCallRecordingOptions) - Recording configuration to be
  used for the call.

### Returns

- [`WhatsAppCallOptionsBuilder`](./WhatsAppCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let recordingOptions = new WhatsAppCallRecordingOptions("AUDIO");
let whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder();
whatsAppCallOptionsBuilder.setRecordingOptions(recordingOptions);
```

\
\
<a id="set-custom-data"></a>

## `setCustomData(customData)`

### Description

Setter for the `customData` field.

### Arguments

- `customData`: [`CustomData`](./CustomData) - Object containing custom additional information related to the outgoing
  call. Empty by default.

### Returns

- [`WhatsAppCallOptionsBuilder`](./WhatsAppCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder();
whatsAppCallOptionsBuilder.setCustomData({"city": "New York"});
```

\
\
<a id="set-auto-reconnect"></a>

## `setAutoReconnect(autoReconnect)`

### Description

Setter for the `autoReconnect` field.

### Arguments

- `autoReconnect`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -`true`
  if the call should reconnect in case of connection loss. Disabled by default.

### Returns

- [`WhatsAppCallOptionsBuilder`](./WhatsAppCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder();
whatsAppCallOptionsBuilder.setAutoReconnect(true);
```

\
\
<a id="set-platform-options"></a>

## `setPlatformOptions(platformOptions)`

### Description

Setter for the `platformOptions` field.

### Arguments

- `platformOptions`: [`PlatformOptions`](./PlatformOptions) - Configuration of
  the [application and entity](https://www.infobip.com/docs/cpaas-x/application-and-entity-management) that the call
  should be associated with.

### Returns

- [`WhatsAppCallOptionsBuilder`](./WhatsAppCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder();
whatsAppCallOptionsBuilder.setPlatformOptions(PlatformOptions.builder()
        .setApplicationId("my-application-id")
        .setEntityId("my-entity-id")
        .build());
```

\
\
<a id="build"></a>

## `build()`

### Description

Builds a new instance of the `WhatsAppCallOptions`.

### Arguments

- `none`

### Returns

- [`WhatsAppCallOptions`](./WhatsAppCallOptions) - Instance of the `WhatsAppCallOptions`.

### Example

```javascript
let whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder();
let whatsAppCallOptions = whatsAppCallOptionsBuilder.build();
```
