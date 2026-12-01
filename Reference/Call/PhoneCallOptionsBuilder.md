- [`setFrom(from: string): PhoneCallOptionsBuilder`](#set-from)
- [`setAudio(audio: boolean): PhoneCallOptionsBuilder`](#set-audio)
- [`setAudioOptions(audioOptions: AudioOptions): PhoneCallOptionsBuilder`](#set-audio-options)
- [`setRecordingOptions(recordingOptions: PhoneCallRecordingOptions): PhoneCallOptionsBuilder`](#set-recording-options)
- [`setMachineDetectionOptions(machineDetectionOptions: MachineDetectionOptions): PhoneCallOptionsBuilder`](#set-machine-detection-options)
- [`setCustomData(customData: CustomData): PhoneCallOptionsBuilder`](#set-custom-data)
- [`setAutoReconnect(autoReconnect: boolean): PhoneCallOptionsBuilder`](#set-auto-reconnect)
- [`setPlatformOptions(platformOptions: PlatformOptions): PhoneCallOptionsBuilder`](#set-platform-options)
- [`build(): PhoneCallOptions`](#build)

\
\
<a id="set-from"></a>

## `setFrom(from)`

### Description

Setter for the `from` field.

### Arguments

- `from`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Phone
  number used when making the call.

### Returns

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setFrom("33712345678");
```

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

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setAudio(false);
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

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let audioOptions = AudioOptions.builder().lowDataMode(true).build();
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setAudioOptions(audioOptions);
```

\
\
<a id="set-recording-options"></a>

## `setRecordingOptions(recordingOptions)`

### Description

Setter for the `recordingOptions` field.

### Arguments

- `recordingOptions`: [`PhoneCallRecordingOptions`](./PhoneCallRecordingOptions) - Recording configuration to be used
  for the call.

### Returns

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let recordingOptions = new PhoneCallRecordingOptions("AUDIO");
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setRecordingOptions(recordingOptions);
```

\
\
<a id="set-machine-detection-options"></a>

## `setMachineDetectionOptions(machineDetectionOptions)`

### Description

Setter for the `machineDetectionOptions` field.

### Arguments

- `machineDetectionOptions`: [`MachineDetectionOptions`](./MachineDetectionOptions) - Machine detection configuration to
  be used for the call.

### Returns

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let machineDetectionOptions = MachineDetectionOptions.builder().setEnabled(true).build();
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setMachineDetectionOptions(machineDetectionOptions);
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

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setCustomData({"city": "New York"});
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

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setAutoReconnect(true);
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

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
phoneCallOptionsBuilder.setPlatformOptions(PlatformOptions.builder()
        .setApplicationId("my-application-id")
        .setEntityId("my-entity-id")
        .build());
```

\
\
<a id="build"></a>

## `build()`

### Description

Builds a new instance of the `PhoneCallOptions`.

### Arguments

- `none`

### Returns

- [`PhoneCallOptions`](./PhoneCallOptions) - Instance of the `PhoneCallOptions`.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
let phoneCallOptions = phoneCallOptionsBuilder.build();
```
