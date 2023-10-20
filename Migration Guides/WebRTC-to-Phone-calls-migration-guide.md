> **Note**
>
> Start your migration process by updating **infobip-rtc** dependency to version 2.1.0 or newer. As before, we publish 
  it as an NPM package and as a standalone JS file hosted on a CDN.

## [`callPhone(phoneNumber: string, phoneCallptions?: PhoneCallOptions): PhoneCall`](./InfobipRTC#call-phone)

If you previously used the [`callPhoneNumber`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/InfobipRTC#call-phone-number)
method, start by migrating to the newly added [`callPhone`](./InfobipRTC#call-phone)
method. As before, this method is used to establish calls between WebRTC and phone endpoints. 

### Arguments

While the first argument, `identity`, is unchanged, the type of the second argument has changed. 
[`PhoneCallOptions`](./PhoneCallOptions) are introduced and should be used instead of previously used 
[`CallPhoneNumberOptions`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/CallPhoneNumberOptions).

Note that by switching to [`PhoneCallOptions`](./PhoneCallOptions), you will be able to configure the use of
[audio filters](./Local-video-and-audio-filters) when making your phone calls.

### Returns

The return type has changed to [`PhoneCall`](./PhoneCall), and should be used instead of the previously available `OutgoingCall`.
Consult the documentation of the [`PhoneCall`](./PhoneCall) to get familiar with the newly added methods that can be 
used with it.

### Example

```javascript
//Initiate a phone call in SDK 1.x
let call = infobipRTC.callPhoneNumber('41793026727', CallPhoneNumberOptions.builder().setFrom('33712345678').build());
```

```javascript 
//Initiate a phone call in SDK 2.0
let call = infobipRTC.callPhone('41793026727', PhoneCallOptions.builder().setFrom('33712345678').build());
```

## [`PhoneCall`](./PhoneCall)

Deprecated [`Call`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/Call) and newly added 
[`PhoneCall`](./PhoneCall) support a similar set of methods, but there are some notable changes:

* [`options`](./PhoneCall#options) method now returns the [`PhoneCallOptions`](./PhoneCallOptions) 
* if you previously configured [`RecordingOptions`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/RecordingOptions)
  on your individual calls, please note that this is not supported yet when migrating to RTC SDK 2.0 (for more details, 
  consult [Recording](#recording) section of the migration guide),
* [`source`](./Call#source) and [`destination`](./Call#destination) methods now return the [`Endpoint`](./Endpoint).

Among newly available methods you will find:

* [`counterpart`](./Call#counterpart) method used to simplify accessing the remote endpoint,
* [`audioFilter`](./Call#audio-filter) method that returns the audio filter being used during the phone call,
* [`setAudioFilter(audioFilter)`](./Call#set-audio-filter) method that configures the
  [audio filter](./Local-video-and-audio-filters).

## [`on(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](./Call#on-call)

There are several breaking changes concerning the configuration of the event handler.

Types of `eventName` and `eventHandler` have changed. Get familiar with the new types to understand emitted events and 
how to handle them:

- `eventName`: [`CallsApiEvent`](./CallsApiEvent)
- `eventHandler`: [`CallsEventHandlers`](./CallsEventHandlers) - Function that will be called when a specified event occurs, 
  with exactly one parameter being passed to the function containing event information. 

### [`RINGING`](./CallsApiEvent#ringing) event

There are no changes to the payload of the [`RINGING`](./CallsApiEvent#ringing) event.

### [`EARLY_MEDIA`](./CallsApiEvent#early-media) event

The payload of the [`EARLY_MEDIA`](./CallsApiEvent#early-media) event has changed. `MediaStream` object passed in the
[`EARLY_MEDIA`](./CallsApiEvent#early-media) event now specifically corresponds to the media to be played before 
establishing a call.

```javascript
//Payloads of `early-media` event in SDK 1.x
event = { localStream: streamObject, remoteStream: streamObject }
```

```javascript 
//Payloads of CallsApiEvent.EARLY_MEDIA event in SDK 2.0
event = { stream: MediaStream }
```

### [`ESTABLISHED`](./CallsApiEvent#established) event

The payload of the [`ESTABLISHED`](./CallsApiEvent#established) event has changed. `MediaStream` object passed in the 
[`ESTABLISHED`](./CallsApiEvent#established) event now corresponds to the common audio media stream only.

```javascript
//Payload of `established` event in SDK 1.x
event = { localStream: streamObject, remoteStream: streamObject }
```

```javascript 
//Payload of CallsApiEvent.ESTABLISHED event in SDK 2.0
event = { stream: MediaStream }
```

### [`HANGUP`](./CallsApiEvent#hangup) event

The payload of the [`HANGUP`](./CallsApiEvent#hangup) event has been expanded with the [`TotalMediaStats`](./TotalMediaStats).

```javascript 
//Payload of CallsApiEvent.HANGUP event in SDK 2.0
event = { errorCode: ErrorCode, totalMediaStats: TotalMediaStats }
```

### [`ERROR`](./CallsApiEvent#error) event

There are no changes to the payload of the [`ERROR`](./CallsApiEvent#error) event.

When using SDK 2.0, you may encounter
[`Calls API error codes`](https://www.infobip.com/docs/essentials/response-status-and-error-codes#calls-api-error-codes) 
and [`WebRTC error codes`](https://www.infobip.com/docs/essentials/response-status-and-error-codes#webrtc-error-codes).

Note that [`ERROR`](./CallsApiEvent#error) event is now emitted only when a call encounters an error which **does not** 
hang up the call, unlike before.

### Example

Let's assume you have an audio HTML element with the id `callAudio`.

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();

let phoneCall = infobipRTC.callPhone('41793026727');

phoneCall.on(CallsApiEvent.RINGING, () => {
    console.log('Ringing...');
});
phoneCall.on(CallsApiEvent.EARLY_MEDIA, (event) => {
    console.log('Ringtone playing...');
    $('#callAudio').srcObject = event.stream;
});
phoneCall.on(CallsApiEvent.ESTABLISHED, (event) => {
    console.log('Call established...');
     $('#callAudio').srcObject = event.stream;
});
phoneCall.on(CallsApiEvent.HANGUP, (event) => {
    console.log(`Call finished. Status: ${event.errorCode.name}`);
});
phoneCall.on(CallsApiEvent.ERROR, (event) => {
    console.log(`An error has occurred. Error: ${event.errorCode.name}`);
});
```

<a name="recording"></a>
## Recording

If you already have [Recording add-on](https://www.infobip.com/docs/voice-and-video/add-ons#recording) enabled on account
level, you can set the recording preferences under `Channels & Numbers > WebRTC > Recording` or control it via `ALWAYS`,
`ON_DEMAND` and `DISABLED` recording flag when [generating the token](https://www.infobip.com/docs/api#programmable-communications/webrtc/generate-webrtc-token)
for the session.

When `ON_DEMAND` flag is used, [`RecordingOptions`](./RecordingOptions) should be passed via
[`PhoneCallOptions`](./PhoneCallOptions). Note that [`RecordingOptions`](./RecordingOptions) are different from the previously
available [`RecordingOptions`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/RecordingOptions) (1.x).

To determine the expected behaviour when combining any of these three elements, consult the
[`Outcome of the recording`](https://www.infobip.com/docs/voice-and-video/webrtc#recordwebrtc-calls-features) table.

To access recording files, use the available [`API`](https://www.infobip.com/docs/api/channels/voice/calls/files-and-recordings/get-dialogs-recordings) 
or [`Portal`](https://portal.infobip.com/apps/voice/recording/dialogs), passing [`call identifier`](./Call#id) as the `callId` parameter.
