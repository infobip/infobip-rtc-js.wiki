- [`id(): string`](#id)
- [`options(): CallOptions`](#options)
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
- [`lowDataMode(enabled: boolean): void`](#low-data-mode)
- [`on(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#on-call)

\
\
<a name="id"></a>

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
<a name="options"></a>

## `options()`

### Description

Returns the call options this call was started with.

### Arguments

- `none`

### Returns

- [`CallOptions`](./CallOptions) - Call options the call was started with.

\
\
<a name="status"></a>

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
console.log(`WebRTC call status: ${webrtcCall.status()}`);
```

\
\
<a name="duration"></a>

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
    let seconds = ('0' + Math.floor(durationInSeconds % 60)).slice(-2);
    let minutes = ('0' + (Math.floor(durationInSeconds / 60) % 60)).slice(-2);
    let hours = ('0' + Math.floor(durationInSeconds / 3600)).slice(-2);
    console.log(`Duration: ${hours}:${minutes}:${seconds}`);
});
```

\
\
<a name="start-time"></a>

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
<a name="establish-time"></a>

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
<a name="end-time"></a>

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
<a name="mute"></a>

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
        .catch(error => console.log("Error: {}", error));
});
```

\
\
<a name="muted"></a>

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
    let muted = webrtcCall.muted() ? "muted" : "not muted";
    console.log(`Audio is ${muted}`);
});
```

\
\
<a name="send-dtmf"></a>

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
        .catch(error => console.log("Error: {}", error));
});
```

\
\
<a name="source"></a>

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
    console.log("Source of currently established call: {}", webrtcCall.source().identifier);
});
```

\
\
<a name="destination"></a>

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
    console.log("Destination of currently established call: {}", webrtcCall.destination().identifier);
});
```

\
\
<a name="counterpart"></a>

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
    console.log("Remote side of currently established call: {}", webrtcCall.counterpart().identifier);
});
```

\
\
<a name="hangup"></a>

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
<a name="set-audio-input-device"></a>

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
        .catch(error => console.log("Error: {}", error));
});
```

\
\
<a name="set-audio-filter"></a>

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
<a name="audio-filter"></a>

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
<a name="clear-audio-filter"></a>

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
<a name="low-data-mode"></a>

## `lowDataMode(enabled)`

### Description

Sets data consumption for audio calls based on the `enabled` argument.
If `enabled` is set to `true`, audio quality will worsen, as data consumption will be lower.

### Arguments

- [`enabled`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - boolean value which sets the data consumption mode. If set to `true`, data consumption will be lowered, if set to `false`, data consumption will be back to default.

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    webrtcCall.lowDataMode(true)
});
```

\
\
<a name="on-call"></a>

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
      event = {stream: MediaStream}
      ```

  - [`ESTABLISHED`](./CallsApiEvent#established) -
      A [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object representing the media in
      the call is received in the event object.

      ```javascript
      event = {stream: MediaStream}
      ```

  - [`HANGUP`](./CallsApiEvent#hangup) - Error code data is received in the event object containing three
      [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) values that
      describe why the call hung up.

      ```javascript
      event = {id: string, name: string, description: string}
      ```

  - [`ERROR`](./CallsApiEvent#error) - Error code data is received in the event object containing three
      [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) values that
      describe what caused the error.

      ```javascript
      event = {id: string, name: string, description: string}
      ```

  - [`NETWORK_QUALITY_CHANGED`](./CallsApiEvent#network-quality-changed) - A [NetworkQuality](./NetworkQuality) object
      is received in the event describing the network quality of a local participant.

      ```javascript
      event = NetworkQuality
      ```

  - [`REMOTE_NETWORK_QUALITY_CHANGED`](./CallsApiEvent#remote-network-quality-changed) - A [NetworkQuality](./NetworkQuality) object
      is received in the event describing the network quality of a remote participant.

      ```javascript
      event = NetworkQuality
      ```

### Returns

- `N/A`

### Example

Let's assume you have an audio HTML element with the id `callAudio`.

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');

webrtcCall.on(CallsApiEvent.RINGING, () => {
    console.log('Ringing...');
});
webrtcCall.on(CallsApiEvent.EARLY_MEDIA, (event) => {
    console.log('Ringtone playing...');
    $('#callAudio').srcObject = event.stream;
});
webrtcCall.on(CallsApiEvent.ESTABLISHED, (event) => {
    $('#callAudio').srcObject = event.stream;
});
webrtcCall.on(CallsApiEvent.HANGUP, (event) => {
    console.log(`Call finished. Status: ${event.name}`);
});
webrtcCall.on(CallsApiEvent.ERROR, (event) => {
    console.log(`An error has occurred. Error: ${event.name}`);
});
webrtcCall.on(CallsApiEvent.NETWORK_QUALITY_CHANGED, (event) => {
    console.log(`Local network quality is: ${NetworkQuality[event]}`);
});
webrtcCall.on(CallsApiEvent.REMOTE_NETWORK_QUALITY_CHANGED, (event) => {
    console.log(`Remote network quality is: ${NetworkQuality[event]}`);
});
```
