- [`id(): string`](#id)
- [`options(): CallOptions`](#options)
- [`customData(): CustomData`](#custom-data)
- [`status(): CallStatus`](#status)
- [`duration(): number`](#duration)
- [`startTime(): Date`](#start-time)
- [`establishTime(): Date`](#establish-time)
- [`endTime(): Date`](#end-time)
- [`mute(shouldMute: boolean): Promise<void>`](#mute)
- [`muted(): boolean`](#muted)
- [`sendDTMF(dtmf: string): Promise<void>`](#send-dtmf)
- [`source(): Endpoint`](#source)
- [`destination(): Endpoint`](#destination)
- [`counterpart(): Endpoint`](#counterpart)
- [`hangup(): void`](#hangup)
- [`setAudioInputDevice(deviceId: string): Promise<void>`](#set-audio-input-device)
- [`setAudioFilter(audioFilter: AudioFilter): Promise<void>`](#set-audio-filter)
- [`audioFilter(): AudioFilter`](#audio-filter)
- [`clearAudioFilter(): Promise<void>`](#clear-audio-filter)
- [`setAudioQualityMode(audioQualityMode: AudioQualityMode): void`](#set-audio-quality-mode)
- [`audioQualityMode(): AudioQualityMode`](#audio-quality-mode)
- [`on(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#on-call)
- [`removeListener(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#remove-listener-call)

\
\
<a id="id"></a>

## `id()`

### Description

Returns a unique call identifier on Infobip RTC platform.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Call ID.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.callWebrtc('alice');
console.log(`Call ID: ${call.id()}`);
```

\
\
<a id="options"></a>

## `options()`

### Description

Returns the call options this call was started with.

### Arguments

- `none`

### Returns

- [`CallOptions`](./CallOptions) - Call options the call was started with.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder().build());
console.log(`Call options: ${JSON.stringify(webrtcCall.options())}`);
```

\
\
<a id="custom-data"></a>

## `customData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`CustomData`](./CustomData) - Value of the `customData` field that is defined as an object of key-value `string` pairs.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCallOptions = WebrtcCallOptions.builder().setCustomData({'city': 'New York'}).build();
let webrtcCall = infobipRTC.callWebrtc('alice', webrtcCallOptions);
console.log(`Custom data: ${JSON.stringify(webrtcCall.customData())}`);
```

\
\
<a id="status"></a>

## `status()`

### Description

Returns current call status.

### Arguments

- `none`

### Returns

- [`CallStatus`](./CallStatus) - Call status.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
console.log(`Call status: ${webrtcCall.status()}`);
```

\
\
<a id="duration"></a>

## `duration()`

### Description

Returns call duration in seconds calculated from the time call was established. Initially, duration is 0.

### Arguments

- `none`

### Returns

- [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Call duration in
  seconds.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.HANGUP, _ => {
    let durationInSeconds = webrtcCall.duration();
    let seconds = `${String(Math.floor(durationInSeconds % 60)).padStart(2, '0')}`;
    let minutes = `${String(Math.floor(durationInSeconds / 60) % 60).padStart(2, '0')}`;
    let hours = `${String(Math.floor(durationInSeconds / 3600)).padStart(2, '0')}`;
               
    console.log(`Duration: ${hours}:${minutes}:${seconds}`);
});
```

\
\
<a id="start-time"></a>

## `startTime()`

### Description

Returns the time when the call started (but not yet established). Initially, startTime is `undefined`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) - Time when the call
  started.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
console.log(`Start time: ${webrtcCall.startTime()}`);
```

\
\
<a id="establish-time"></a>

## `establishTime()`

### Description

Returns the time when the call was established. Initially, establishTime is `undefined`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) - Time when the call
  was established.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    console.log(`Establish time: ${webrtcCall.establishTime()}`);
});
```

\
\
<a id="end-time"></a>

## `endTime()`

### Description

Returns the time when the call finished. Initially, endTime is `undefined`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) - Time when the call
  finished.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');

webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    webrtcCall.hangup();
});

webrtcCall.on(CallsApiEvent.HANGUP, _ => {
    console.log(`End time: ${calwebrtcCalll.endTime()}`);
});
```

\
\
<a id="mute"></a>

## `mute(shouldMute)`

### Description

Toggles mute option.

### Arguments

- `shouldMute`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  Whether the audio should be muted after this action.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    webrtcCall.mute(true)
        .catch(error => console.log(`Error: ${error}`));
});
```

\
\
<a id="muted"></a>

## `muted()`

### Description

Returns information whether the audio is muted.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - `true` if
  audio is muted, otherwise `false`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    webrtcCall.mute(true);
    let muted = webrtcCall.muted() ? 'muted' : 'not muted';
    console.log(`Audio is ${muted}`);
});
```

\
\
<a id="send-dtmf"></a>

## `sendDTMF(dtmf)`

### Description

Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments
- dtmf: [`String`](https://developer.apple.com/documentation/swift/string) - One of the allowed DTMF characters:
  - digits: 0 to 9
  - letters: A to D
  - symbols: * and #

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    webrtcCall.sendDTMF('1')
        .catch(error => console.log(`Error: ${error}`));
});
```

\
\
<a id="source"></a>

## `source()`

### Description

Returns the endpoint from which the call originated.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - Endpoint which initiated the call.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    console.log(`Source of the currently established call: ${webrtcCall.source().identifier}`);
});
```

\
\
<a id="destination"></a>

## `destination()`

### Description

Returns the endpoint that received the call.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - Endpoint which received the call.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    console.log(`Destination of the currently established call: ${webrtcCall.destination().identifier}`);
});
```

\
\
<a id="counterpart"></a>

## `counterpart()`

### Description

Returns the remote endpoint relating to this call. This isn't dependent on where the call originated, but who is calling this method.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - Remote endpoint with which the user is connected

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    console.log(`Remote side of the currently established call: ${webrtcCall.counterpart().identifier}`);
});
```

\
\
<a id="hangup"></a>

## `hangup()`

### Description

Hangs up a call, which ends up in both parties receiving a `hangup` event, after the hangup is processed by Infobip
WebRTC platform.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    webrtcCall.hangup();
});
```

\
\
<a id="set-audio-input-device"></a>

## `setAudioInputDevice(deviceId)`

### Description

Sets the audio input device with the given id to be used during the call.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Audio input device identifier.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    webrtcCall.setAudioInputDevice('audioDeviceId')
        .catch(error => console.log(`Error: ${error}`));
});
```

\
\
<a id="set-audio-filter"></a>

## `setAudioFilter(audioFilter)`

### Description

Sets the audio filter to be used during the call. 
Passing `null` will remove and release any already existing audio filter. 

### Arguments

- `audioFilter`: [`AudioFilter`](./AudioFilter) - An object instance which implements the `AudioFilter` interface.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves once the filter has been applied to the current audio stream.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
let audioFilter = createAudioFilterImplementation();
webrtcCall.setAudioFilter(audioFilter);
```

\
\
<a id="audio-filter"></a>

## `audioFilter()`

### Description

Returns the audio filter that is used during the call.

### Arguments

- `none`

### Returns

- [`AudioFilter`](./AudioFilter) - An object instance which implements the `AudioFilter` interface.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.setAudioFilter(createAudioFilterImplementation());
let audioFilter = webrtcCall.audioFilter();
```

\
\
<a id="clear-audio-filter"></a>

## `clearAudioFilter()`

### Description

Convenience method that is used to remove the audio filter if it is present.

### Arguments

- `none`

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves once the filter has been removed.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.setAudioFilter(createAudioFilterImplementation());

webrtcCall.clearAudioFilter();
```

\
\
<a id="set-audio-quality-mode"></a>

## `setAudioQualityMode(audioQualityMode)`

### Description

Sets the audio quality mode to a given enum value.

### Arguments

- [`audioQualityMode`](./AudioQualityMode) - Enum value that corresponds to the audio quality mode.

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    webrtcCall.setAudioQualityMode(AudioQualityMode.LOW_DATA)
});
```

\
\
<a id="audio-quality-mode"></a>

## `audioQualityMode()`

### Description

Returns the audio quality mode that is used during the call.

### Arguments

- `none`

### Returns

- [`AudioQualityMode`](./AudioQualityMode) - Enum value that corresponds to the audio quality mode.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
console.log(`Audio quality mode: ${webrtcCall.audioQualityMode()}`);
```

\
\
<a id="on-call"></a>

## `on(eventName, eventHandler)`

### Description

Configures the event handler for call events.

### Arguments

- `eventName`: [`CallsApiEvent`](./CallsApiEvent) -
  Name of the application call event. Allowed values are a subset of [`CallsApiEvent`](./CallsApiEvent).
- `eventHandler`: `CallsEventHandlers` - Function that will be called when specified event occurs, with exactly one parameter being
  passed to the function containing event information. Depending on the event, the passed parameter will contain a set
  of fields that will describe the event, namely:

  - [`RINGING`](./CallsApiEvent#ringing) - No additional data is provided in the event object.

      ```javascript
      event = {}
      ```

  - [`EARLY_MEDIA`](./CallsApiEvent#early-media) -
      A [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object representing the media
      being played is received in the event object.

      ```javascript
      event = { stream: MediaStream }
      ```

  - [`ESTABLISHED`](./CallsApiEvent#established) -
      A [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object representing the media in
      the call is received in the event object.

      ```javascript
      event = { stream: MediaStream }
      ```

  - [`HANGUP`](./CallsApiEvent#hangup) - A received [`ErrorCode`](./ErrorCode) object provides details about the reason
    for the call hang-up, along with a [`TotalMediaStats`](./TotalMediaStats) object that offers a comprehensive summary
    of the call's audio statistics.

      ```javascript
      event = { errorCode: ErrorCode, totalMediaStats: TotalMediaStats }
      ```

  - [`ERROR`](./CallsApiEvent#error) - A received [`ErrorCode`](./ErrorCode) object provides details about the reason
    for the error occurrence.

      ```javascript
      event = { errorCode: ErrorCode }
      ```

  - [`TALKING_WHILE_MUTED`](./CallsApiEvent#talking-while-muted) - No additional data is provided in the
    event object.

      ```javascript
      event = {}
      ```

  - [`NETWORK_QUALITY_CHANGED`](./CallsApiEvent#network-quality-changed) - An event containing a
    [NetworkQuality](./NetworkQuality) and a [CurrentMediaStats](./CurrentMediaStats) objects provides details on the
    network quality of a local participant and its corresponding media stats.

      ```javascript
      event = { networkQuality: NetworkQuality, currentMediaStats: CurrentMediaStats }
      ```
  
  - [`CALL_RECORDING_STARTED`](./CallsApiEvent#call-recording-started) - An event that is triggered once
    a call recording starts. It includes [RecordingType](./RecordingType) object which details the type of recording initiated.

      ```javascript
      event = { recordingType: RecordingType }
      ```

  - [`RECONNECTING`](./CallsApiEvent#reconnecting) - No additional data is provided in the
    event object.

      ```javascript
      event = {}
      ```

  - [`RECONNECTED`](./CallsApiEvent#reconnected) - No additional data is provided in the
    event object.

      ```javascript
      event = {}
      ```

### Returns

- `N/A`

### Example

Let's assume you have an audio HTML element with the id `callAudio`.

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let phoneCall = infobipRTC.callPhone('41793026727');

phoneCall.on(CallsApiEvent.RINGING, () => {
    console.log('Ringing...');
});
phoneCall.on(CallsApiEvent.EARLY_MEDIA, (event) => {
    console.log('Ringtone playing...');
    $('#callAudio').srcObject = event.stream;
});
phoneCall.on(CallsApiEvent.ESTABLISHED, (event) => {
    $('#callAudio').srcObject = event.stream;
});
phoneCall.on(CallsApiEvent.HANGUP, (event) => {
    console.log(`Call finished. Status: ${event.errorCode.name}`);
});
phoneCall.on(CallsApiEvent.ERROR, (event) => {
    console.log(`An error has occurred. Error: ${event.errorCode.name}`);
});
phoneCall.on(CallsApiEvent.TALKING_WHILE_MUTED, (event) => {
    console.log(`You are talking while muted. Do you want to unmute?`);
});
phoneCall.on(CallsApiEvent.NETWORK_QUALITY_CHANGED, (event) => {
  console.log(`Local network quality is: ${NetworkQuality[event.networkQuality]}`);
});
phoneCall.on(CallsApiEvent.CALL_RECORDING_STARTED, (event) => {
    console.log(`Call recording started with type: ${event.recordingType}`);
});
phoneCall.on(CallsApiEvent.DISCONNECTED, (event) => {
    console.log('Call disconnected!');
});
phoneCall.on(CallsApiEvent.RECONNECTED, (event) => {
    console.log('Call reconnected!');
});
```

\
\
<a id="remove-listener-call"></a>

## `removeListener(eventName, eventHandler)`

### Description

Removes a previously registered call event handler. Pass the exact same handler function reference that was used with [`on(...)`](#on-call).

### Arguments

- `eventName`: [`CallsApiEvent`](./CallsApiEvent) -
  Name of the call event.
- `eventHandler`: `CallsEventHandlers` - The same function reference that was previously registered with [`on(...)`](#on-call).

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');

const onEstablished = (event) => {
    console.log('Call established.');
};

webrtcCall.on(CallsApiEvent.ESTABLISHED, onEstablished);

// later
webrtcCall.removeListener(CallsApiEvent.ESTABLISHED, onEstablished);
