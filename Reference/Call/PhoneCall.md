# `extends` [`Call`](./Call)

- [`options(): PhoneCallOptions`](#options)
- [`on(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#on-call)
- [`removeListener(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#remove-listener-call)

\
\
<a id="options"></a>

## `options()`

### Description

Returns the options this call was started with.

### Arguments

- `none`

### Returns

- [`PhoneCallOptions`](./PhoneCallOptions) - Options that this call was started with.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let phoneCall = infobipRTC.callPhone('41793026727', PhoneCallOptions.builder()
    .setAutoReconnect(true) // Required in order to receive RECONNECTING and RECONNECTED events
    .setFrom('33712345678')
    .build());
console.log(`Call options: ${JSON.stringify(phoneCall.options())}`);
```

\
\
<a id="on-call"></a>

## `on(eventName, eventHandler)`

### Description

Configures the event handler for phone call events.

### Arguments

- `eventName`: [`CallsApiEvent`](./CallsApiEvent) -
  Name of the application call event. Allowed values are a subset of [`CallsApiEvent`](./CallsApiEvent).
- `eventHandler`: `CallsEventHandlers` - Function that will be called when specified event occurs, with exactly one
  parameter being passed to the function containing event information. Depending on the event, the passed parameter will
  contain a set of fields that will describe the event, namely:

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

  - [`NETWORK_QUALITY_CHANGED`](./CallsApiEvent#network-quality-changed) - An event containing a
    [NetworkQuality](./NetworkQuality) and a [CurrentMediaStats](./CurrentMediaStats) objects that provides details on the
    network quality of a local participant and its corresponding media stats.

      ```javascript
      event = { networkQuality: NetworkQuality, currentMediaStats: CurrentMediaStats }
      ```

  - [`CALL_RECORDING_STARTED`](./CallsApiEvent#call-recording-started) - An event that is triggered once
    a call recording starts. It includes [RecordingType](./RecordingType) enum value which corresponds to the type of
    recording initiated.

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

  - [`TALKING_WHILE_MUTED`](./CallsApiEvent#talking-while-muted) - No additional data is provided in the
    event object.

      ```javascript
      event = {}
      ```

  - [`MACHINE_DETECTION_FINISHED`](./CallsApiEvent#machine-detection-finished) - An event containing the detection
    result and [`ConfidenceRating`](./ConfidenceRating).

      ```javascript
      event = { detectionResult: string, confidenceRating: ConfidenceRating }
      ```

  - [`MACHINE_DETECTION_FAILED`](./CallsApiEvent#machine-detection-failed) - An event containing the reason for the
    failure.

      ```javascript
      event = { reason: string }
      ```

### Returns

- `N/A`

### Example

Let's assume you have an audio HTML element with the id `callAudio`.

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let machineDetectionOptions = MachineDetectionOptions.builder().setEnabled(true).build();
let phoneCall = infobipRTC.callPhone('41793026727', PhoneCallOptions.builder()
        .setAutoReconnect(true) // Required in order to receive RECONNECTING and RECONNECTED events
        .setFrom('33712345678')
        .setMachineDetectionOptions(machineDetectionOptions)
        .build());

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

phoneCall.on(CallsApiEvent.NETWORK_QUALITY_CHANGED, (event) => {
    console.log(`Local network quality is: ${NetworkQuality[event.networkQuality]}`);
});

phoneCall.on(CallsApiEvent.CALL_RECORDING_STARTED, (event) => {
    console.log(`Call recording started with type ${event.recordingType}`);
});

phoneCall.on(CallsApiEvent.RECONNECTING, (event) => {
    console.log('Call is being reconnected, hang tight!');
});

phoneCall.on(CallsApiEvent.RECONNECTED, (event) => {
    console.log('You have successfully reconnected the call!');
});

phoneCall.on(CallsApiEvent.TALKING_WHILE_MUTED, (event) => {
    console.log('You are talking while muted. Do you want to unmute?');
});

phoneCall.on(CallsApiEvent.MACHINE_DETECTION_FINISHED, (event) => {
    console.log(`Machine detection finished. Result: ${event.detectionResult}`);
    console.log(`Confidence ratings: ${JSON.stringify(event.confidenceRating)}`);
});

phoneCall.on(CallsApiEvent.MACHINE_DETECTION_FAILED, (event) => {
    console.log(`Machine detection failed. Reason: ${event.reason}`);
});
```

\
\
<a id="remove-listener-call"></a>

## `removeListener(eventName, eventHandler)`

### Description

Removes a previously registered phone call event handler. Pass the exact same handler function reference that was used with [`on(...)`](#on-call).

### Arguments

- `eventName`: [`CallsApiEvent`](./CallsApiEvent) -
  Name of the phone call event.
- `eventHandler`: `CallsEventHandlers` - The same function reference that was previously registered with [`on(...)`](#on-call).

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let phoneCall = infobipRTC.callPhone('41793026727');

const handleHangup = (event) => {
    console.log(`Call finished. Status: ${event.errorCode.name}`);
};

phoneCall.on(CallsApiEvent.HANGUP, handleHangup);

// later
phoneCall.removeListener(CallsApiEvent.HANGUP, handleHangup);