> **Note**
>
> Start your migration process by updating **infobip-rtc** dependency to version 2.1.0 or newer. As before, we publish 
  it as an NPM package and as a standalone JS file hosted on a CDN.

## [`callWebrtc(identity: string, options?: WebrtcCallOptions): WebrtcCall`](./InfobipRTC#call-webrtc)

If you previously used the [`call`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/InfobipRTC#call)
method, start by migrating to the newly added [`callWebrtc`](./InfobipRTC#call-webrtc)
method. As before, this method is used to establish calls between two WebRTC endpoints. 

### Arguments

While the first argument, `identity`, is unchanged, the type of the second argument has changed. 
[`WebrtcCallOptions`](./WebrtcCallOptions) are introduced and should be used instead of the previously used 
[`CallOptions`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/CallOptions).

Note that by switching to [`WebrtcCallOptions`](./WebrtcCallOptions), you will be able to configure the use of
[audio and video filters](./Local-video-and-audio-filters) when making your WebRTC calls.

### Returns

The return type has changed to [`WebrtcCall`](./WebrtcCall) and should be used instead of the previously available 
[`OutgoingCall`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/OutgoingCall).
Consult the documentation of the [`WebrtcCall`](./WebrtcCall) to get familiar with the newly added methods that can be 
used with it.

### Example

```javascript
//Initiate a call with video in SDK 1.x
let call = infobipRTC.call('Alice', CallOptions.builder().setVideo(true).build());
```

```javascript 
//Initiate a call with video in SDK 2.0
let call = infobipRTC.callWebrtc('Alice', WebrtcCallOptions.builder().setVideo(true).build());
```

## [`WebrtcCall`](./WebrtcCall)

Deprecated [`Call`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/Call) and newly added 
[`WebrtcCall`](./WebrtcCall) support a similar set of methods, but there are some notable changes:

* [`options`](./WebrtcCall#options) method now returns the [`WebrtcCallOptions`](./WebrtcCallOptions) 
* if you previously configured [`RecordingOptions`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/RecordingOptions) 
  on your individual calls, please note that this is not supported yet when migrating to RTC SDK 2.0 (for more details,
  consult [Recording](#recording) section of the migration guide),
* [`source`](./Call#source) and [`destination`](./Call#destination) methods now return the [`Endpoint`](./Endpoint).

Among newly available methods you will find:

* [`counterpart`](./Call#counterpart) method used to simplify accessing the remote endpoint,
* [`pauseIncomingVideo`](./WebrtcCall#pause-incoming-video) and [`resumeIncomingVideo`](./WebrtcCall#resume-incoming-video) 
  methods as well as, 
* [`audioFilter`](./Call#audio-filter) and [`videoFilter`](./WebrtcCall#video-filter) methods that return the audio/video 
  filter being used during the WebRTC call,
* [`setAudioFilter(audioFilter)`](./Call#set-audio-filter) and [`setVideoFilter(videoFilter)`](./WebrtcCall#set-video-filter) 
  methods that configure [audio and video filters](Local-video-and-audio-filters).

## [`on(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](./WebrtcCall#on-call)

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
//Payload of `early-media` event in SDK 1.x
event = { localStream: streamObject, remoteStream: streamObject }
```

```javascript 
//Payload of CallsApiEvent.EARLY_MEDIA event in SDK 2.0
event = { stream: MediaStream }
```

### [`ESTABLISHED`](./CallsApiEvent#established) event

The payload of the [`ESTABLISHED`](./CallsApiEvent#established) event has changed. While audio and video media was
passed before, `MediaStream` object passed in the [`ESTABLISHED`](./CallsApiEvent#established) event now corresponds to
the common audio media stream only.

```javascript
//Payload of `established` event in SDK 1.x
event = { localStream: streamObject, remoteStream: streamObject }
```

```javascript 
//Payload of CallsApiEvent.ESTABLISHED event in SDK 2.0
event = { stream: MediaStream }
```

### Local and remote video events

When either side called [`cameraVideo(cameraVideo)`](./WebrtCall#camera-video) and/or 
[`screenShare(screenShare)`](./WebrtCall#screen-share) methods, `updated` event was emitted. 

Instead of it, a set of new events should be handled:

* [`CAMERA_VIDEO_ADDED`](./CallsApiEvent#camera-video-added) 
* [`CAMERA_VIDEO_UPDATED`](./CallsApiEvent#camera-video-updated)
* [`CAMERA_VIDEO_REMOVED`](./CallsApiEvent#camera-video-removed)
* [`SCREEN_SHARE_ADDED`](./CallsApiEvent#screen-share-added)
* [`SCREEN_SHARE_REMOVED`](./CallsApiEvent#screen-share-removed)

* [`REMOTE_CAMERA_VIDEO_ADDED`](./CallsApiEvent#remote-camera-video-added)
* [`REMOTE_CAMERA_VIDEO_REMOVED`](./CallsApiEvent#remote-camera-video-removed)
* [`REMOTE_CAMERA_VIDEO_ADDED`](./CallsApiEvent#remote-screen-share-added)
* [`REMOTE_CAMERA_VIDEO_REMOVED`](./CallsApiEvent#remote-screen-share-removed)

Consult [`CallsApiEvent`](./CallsApiEvent) documentation to get familiar with payloads of the newly added call events. 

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

Let's assume you have an audio HTML element with the id `callAudio` and video HTML elements with the ids `cameraVideo`, `remoteCameraVideo`,
`screenShareVideo`, and `remoteScreenShareVideo`.

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();

let webrtcCall = infobipRTC.callWebrtc('alice');

webrtcCall.on(CallsApiEvent.RINGING, () => {
    console.log('Ringing...');
});
webrtcCall.on(CallsApiEvent.EARLY_MEDIA, (event) => {
    console.log('Ringtone playing...');
    $('#callAudio').srcObject = event.stream;
});
webrtcCall.on(CallsApiEvent.ESTABLISHED, (event) => {
    console.log('Call established...');
     $('#callAudio').srcObject = event.stream;
});
webrtcCall.on(CallsApiEvent.HANGUP, (event) => {
    console.log(`Call finished. Status: ${event.errorCode.name}`);
});
webrtcCall.on(CallsApiEvent.ERROR, (event) => {
    console.log(`An error has occurred. Error: ${event.errorCode.name}`);
});
webrtcCall.on(CallsApiEvent.CAMERA_VIDEO_ADDED, (event) => {
    $('#cameraVideo').srcObject = event.stream;
});
webrtcCall.on(CallsApiEvent.REMOTE_CAMERA_VIDEO_ADDED, (event) => {
    $('#remoteCameraVideo').srcObject = event.stream;
});
webrtcCall.on(CallsApiEvent.SCREEN_SHARE_ADDED, (event) => {
    $('#screenShareVideo').srcObject = event.stream;
});
webrtcCall.on(CallsApiEvent.REMOTE_SCREEN_SHARE_ADDED, (event) => {
    $('#remoteScreenShareVideo').srcObject = event.stream;
});
webrtcCall.on(CallsApiEvent.REMOTE_MUTED, (event) => {
    console.log(`Remote user is muted`);
});
webrtcCall.on(CallsApiEvent.REMOTE_UNMUTED, (event) => _ => {
    console.log(`Remote user is unmuted`);
});
```

## Receiving a WebRTC call

When migrating to SDK 2.0, in order to receive a WebRTC call, you will need to register the `incoming-webrtc-call` event
handler of [`InfobipRTC`](https://github.com/infobip/infobip-rtc-js/wiki/InfobipRTC) client, replacing the previously
available `incoming-call` event.

```javascript
//Receiving a WebRTC call in SDK 1.x
infobipRTC.on('incoming-call', function (incomingCallEvent) {
    const incomingCall = incomingCallEvent.incomingCall();
    console.log('Received incoming call from: ' + incomingCall.source().identity);

    incomingCall.on('established', function () {
    });
    incomingCall.on('hangup', function () {
    });

    incomingCall.accept(); // or incomingCall.decline();
});
```

```javascript
//Receiving a WebRTC call in SDK 2.0
infobipRTC.on('incoming-webrtc-call', function (incomingWebrtcCallEvent) {
    const incomingCall = incomingWebrtcCallEvent.incomingCall();
    console.log('Received incoming call from: ' + incomingCall.source().identifier);

    incomingCall.on(CallsApiEvent.ESTABLISHED, function () {
    });
    
    incomingCall.on(CallsApiEvent.HANGUP, function () {
    });

    incomingCall.accept(); // or incomingCall.decline();
});
```

Note that [`incomingCall`](./IncomingWebrtcCallEvent#incoming-call) method now returns 
[`IncomingWebrtcCall`](./IncomingWebrtcCall), instead of the previously used
[`Call`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/Call).

<a name="recording"></a>
## Recording

If you already have [Recording add-on](https://www.infobip.com/docs/voice-and-video/add-ons#recording) enabled on account
level, you can set the recording preferences under `Channels & Numbers > WebRTC > Recording` or control it via `ALWAYS`,
`ON_DEMAND` and `DISABLED` recording flag when [generating the token](https://www.infobip.com/docs/api#programmable-communications/webrtc/generate-webrtc-token)
for the session.

When `ON_DEMAND` flag is used, [`RecordingOptions`](./RecordingOptions) should be passed via
[`WebrtcCallOptions`](./WebrtcCallOptions). Note that [`RecordingOptions`](./RecordingOptions) are different from the previously
available [`RecordingOptions`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/RecordingOptions) (1.x).

To determine the expected behaviour when combining any of these three elements, consult the
[`Outcome of the recording`](https://www.infobip.com/docs/voice-and-video/webrtc#recordwebrtc-calls-features) table.

To access recording files, use the available [`API`](https://www.infobip.com/docs/api/channels/voice/calls/files-and-recordings/get-dialogs-recordings)
or [`Portal`](https://portal.infobip.com/apps/voice/recording/dialogs), passing [`call identifier`](./Call#id) as the `callId` parameter.
