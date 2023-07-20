> **Note**
>
> Start your migration process by updating **infobip-rtc** dependency to version 2.1.0 or newer. As before, we publish 
  it as an NPM package and as a standalone JS file hosted on a CDN.

## [`joinRoom(roomName: string, options?: RoomCallOptions): RoomCall`](./InfobipRTC#join-room)

WebRTC Conferencing is replaced by WebRTC Rooms, and thereby the former conferencing methods are renamed accordingly.
If you previously used the [`joinConference`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/InfobipRTC#join-conference)
method, start by migrating to the newly added [`joinRoom`](./InfobipRTC#join-room)
method. 

### Arguments

The first argument `conferenceId` is replaced by `roomName` which refers to the name of the room that the user wants to join.
Moreover, the type of the second argument has changed. [`RoomCallOptions`](./RoomCallOptions) are introduced and should 
be used instead of previously used [`ConferenceOptions`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/ConferenceOptions).

Note that by switching to [`RoomCallOptions`](./RoomCallOptions), you will be able to configure the use of
[audio and video filters](./Local-video-and-audio-filters) when joining your room calls.

### Returns

The return type has changed to [`RoomCall`](./RoomCall) and should be used instead of the previously available `Conference`.
Consult the documentation of the [`RoomCall`](./RoomCall) to get familiar with the newly added methods that can be 
used with it.

### Example

```javascript
//Join a conference in SDK 1.x
let conference = infobipRTC.joinConference('conference-demo', ConferenceOptions.builder().audio(true).video(true).build());
```

```javascript 
//Join a room in SDK 2.0
let roomCall = infobipRTC.joinRoom('room-demo', RoomCallOptions.builder().audio(true).video(true).build());
```

## [`RoomCall`](./RoomCall)

While the newly added 
[`RoomCall`](./RoomCall) supports all the methods available when using the deprecated 
[`Conference`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/Conference), there are several new methods
that are available for the use:

* [`options`](./RoomCall#options) method that returns the [`RoomCallOptions`](./RoomCallOptions) that the room call was started with,
* [`name`](./RoomCall#name) method that returns the room name, 
* [`status`](./RoomCall#status) method that returns the room call status,
* [`duration`](./RoomCall#duration) method that returns the duration of the room call in seconds calculated from the time 
  the room was joined,
* [`joinTime`](./RoomCall#join-time) method that returns the time when the participant joined the room,
* [`leaveTime`](./RoomCall#leave-time) method that returns the time when the participant left the room,
* [`sendDTMF`](./RoomCall#send-dtmf) method that simulates key-press by sending DTMF entry,
* [`cameraOrientation`](./RoomCall#camera-orientation) method that returns the current camera orientation used during the WebRTC call,
* [`setCameraOrientation`](./RoomCall#set-camera-orientation) method that sets a local camera orientation during the room call,
* [`audioFilter`](./RoomCall#audio-filter) and [`videoFilter`](./RoomCall#video-filter) methods that return the audio/video
  filter being used during the room call,
* [`setAudioFilter(audioFilter)`](./RoomCall#set-audio-filter) and [`setVideoFilter(videoFilter)`](./RoomCall#set-video-filter) 
  methods that configure [audio and video filters](./Local-video-and-audio-filters).

Examples of how to use all the listed methods are available in the [`RoomCall`](./RoomCall) documentation.

If you previously configured [`RecordingOptions`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/RecordingOptions)
on your individual conferences, please note that this is not supported yet when migrating to RTC SDK 2.0. For more details,
consult [Recording](#recording) section of the migration guide.

## [`on(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](./RoomCall#on)

There are several breaking changes concerning the configuration of the event handler.

Types of `eventName` and `eventHandler` have changed. Get familiar with the new types to understand emitted events and 
how to handle them:

- `eventName`: [`CallsApiEvent`](./CallsApiEvent)
- `eventHandler`: [`CallsEventHandlers`](./CallsEventHandlers) - Function that will be called when a specified event occurs, 
  with exactly one parameter being passed to the function containing event information. 

### [`ROOM_JOINED`](./CallsApiEvent#room-joined) event

[`ROOM_JOINED`](./CallsApiEvent#room-joined) event replaces the previously emitted `joined` event, and its payload is expanded. 

```javascript
//Payload of `joined` event in SDK 1.x
event = {stream: MediaStream, users: ConferenceUser[]}
```

```javascript 
//Payload of CallsApiEvent.ROOM_JOINED event in SDK 2.0
event = {id: string, name: string, participants: Participant[], stream: MediaStream}
```

### [`ROOM_LEFT`](./CallsApiEvent#room-left) event

[`ROOM_LEFT`](./CallsApiEvent#room-left) event replaces the previously emitted `left` event, and its payload is expanded.

```javascript
//Payload of `left` event in SDK 1.x
event = {}
```

```javascript 
//Payload of CallsApiEvent.ROOM_LEFT event in SDK 2.0
event = {id: string, name: string, description: string, totalMediaStats: TotalMediaStats}
```

### [`ERROR`](./CallsApiEvent#error) event

[`ERROR`](./CallsApiEvent#error) event replaces the previously emitted `error` event, and its payload is expanded.

When using SDK 2.0, you may encounter
[`Calls API error codes`](https://www.infobip.com/docs/essentials/response-status-and-error-codes#calls-api-error-codes)
and [`WebRTC error codes`](https://www.infobip.com/docs/essentials/response-status-and-error-codes#webrtc-error-codes).

```javascript
//Payload of `error` event in SDK 1.x
event = {}
```

```javascript 
//Payload of CallsApiEvent.ERROR event in SDK 2.0
event = {id: string, name: string, description: string}
```

### Local video events

Events that are emitted when calling [`cameraVideo(cameraVideo)`](./RoomCall#camera-video) and/or 
[`screenShare(screenShare)`](./RoomCall#screen-share) methods have changed, hence you should handle:

* [`CAMERA_VIDEO_ADDED`](./CallsApiEvent#camera-video-added) instead of `local-camera-video-added`, 
* [`CAMERA_VIDEO_UPDATED`](./CallsApiEvent#camera-video-updated) instead of `local-camera-video-updated`,
* [`CAMERA_VIDEO_REMOVED`](./CallsApiEvent#camera-video-removed) instead of `local-camera-video-removed`,
* [`SCREEN_SHARE_ADDED`](./CallsApiEvent#screen-share-added) instead of `local-screen-share-added`,
* [`SCREEN_SHARE_REMOVED`](./CallsApiEvent#screen-share-removed) instead of `local-screen-share-added`.

Payload of [`SCREEN_SHARE_REMOVED`](./CallsApiEvent#screen-share-removed) event has changed, and now includes a 
[`VideoRemovalReason`](./VideoRemovalReason) enum value.

### Participants' state events

To handle events emitted when a room participant joins, leaves, or its state changes, there is a list of changes in 
configuring the event handler that should be made:

* [`PARTICIPANT_JOINED`](./CallsApiEvent#participant-joined) replaces `user-joined`,
* [`PARTICIPANT_LEFT`](./CallsApiEvent#participant-left) replaces `user-left`,
* [`PARTICIPANT_MUTED`](./CallsApiEvent#participant-muted) replaces `user-muted`,
* [`PARTICIPANT_UNMUTED`](./CallsApiEvent#participant-unmuted) replaces `user-unmuted`,
* [`PARTICIPANT_STARTED_TALKING`](./CallsApiEvent#participant-started-talking) replaces `user-talking`,
* [`PARTICIPANT_STOPPED_TALKING`](./CallsApiEvent#participant-stopped-talking) replaces `user-stopped-talking`.

The payloads of listed events represent the [`Participant`](./Participant) object, instead of the previously used `ConferenceUser`.

```javascript
//Payload of the participants' state events in SDK 1.x
event = {user: ConferenceUser}
```

```javascript 
//Payload of the participants' state events in SDK 2.0
event = {participant: Participant}
```

Additionally, several events are newly available when migrating to SDK 2.0, including:

* [`PARTICIPANT_JOINING`](./CallsApiEvent#participant-joining),
* [`PARTICIPANT_DEAF`](./CallsApiEvent#participant-deaf),
* [`PARTICIPANT_UNDEAF`](./CallsApiEvent#participant-undeaf).

Descriptions of the listed events and examples of how to handle them are available in the 
[`RoomCall`](./RoomCall#on) documentation.

### Participants' video events

To handle events emitted when room participant shares or stops sharing camera and/or screen video streams, there is a 
list of changes in configuring the event handler that should be made:

* [`PARTICIPANT_CAMERA_VIDEO_ADDED`](./CallsApiEvent#participant-camera-video-added) replaces `user-camera-video-added`,
* [`PARTICIPANT_CAMERA_VIDEO_REMOVED`](./CallsApiEvent#participant-camera-video-removed) replaces `user-camera-video-removed`,
* [`PARTICIPANT_SCREEN_SHARE_ADDED`](./CallsApiEvent#participant-screen-share-added) replaces `user-screenshare-added`,
* [`PARTICIPANT_SCREEN_SHARE_REMOVED`](./CallsApiEvent#participant-screen-share-added)) replaces `user-screenshare-removed`.

As previously explained, the payloads of listed events contain the [`Participant`](./Participant) object, instead of the
previously used `ConferenceUser`.

### Reconnect events

Note that events `reconnecting` and `reconnected`, previously available in SDK 1.x, are not supported at the time of 
release of SDK 2.0, but should be added shortly after.

### Example

Let's assume you have an audio HTML element with the id `remoteAudio` and video HTML elements with the ids `localVideo`
and `localScreenShare`.

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();

let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());

roomCall.on(CallsApiEvent.ROOM_JOINED, function (event) {
  $('#remoteAudio').srcObject = event.stream;
  var participants = event.participants.map(participant => participant.endpoint.identifier).join(", ");
  console.log(`You have joined the room with ${event.participants.length} more participants: ${participants}`);
});

roomCall.on(CallsApiEvent.ROOM_LEFT, function (event) {
  console.log(`You have left the room with error code: ${event.errorCode.name}.`);
});

roomCall.on(CallsApiEvent.ERROR, function (event) {
  console.log(`Error! ${event.errorCode.name}`);
});

roomCall.on(CallsApiEvent.PARTICIPANT_JOINED, function (event) {
  console.log(`${event.participant.endpoint.identifier} joined the room call.`);
});

roomCall.on(CallsApiEvent.PARTICIPANT_LEFT, function (event) {
  console.log(`${event.participant.endpoint.identifier} left the room call.`);
});

roomCall.on(CallsApiEvent.PARTICIPANT_MUTED, function (event) {
  console.log(`${event.participant.endpoint.identifier} muted.`);
});

roomCall.on(CallsApiEvent.PARTICIPANT_UNMUTED, function (event) {
  console.log(`${event.participant.endpoint.identifier} unmuted.`);
});

roomCall.on(CallsApiEvent.CAMERA_VIDEO_ADDED, function (event) {
  $('#localVideo').srcObject = event.stream;
});

roomCall.on(CallsApiEvent.CAMERA_VIDEO_UPDATED, function (event) {
  $('#localVideo').srcObject = event.stream;
});

roomCall.on(CallsApiEvent.CAMERA_VIDEO_REMOVED, function (event) {
  $('#localVideo').srcObject = null;
});
```

<a name="recording"></a>
## Recording

If you already have [Recording add-on](https://www.infobip.com/docs/voice-and-video/add-ons#recording) enabled on account
level, you can set the recording preferences under `Channels & Numbers > WebRTC > Recording` or control it via `ALWAYS`, 
`ON_DEMAND` and `DISABLED` recording flag when [generating the token](https://www.infobip.com/docs/api#programmable-communications/webrtc/generate-webrtc-token)
for the session.

When `ON_DEMAND` flag is used, [`RecordingOptions`](./RecordingOptions) should be passed via
[`RoomCallOptions`](./RoomCallOptions). Note that [`RecordingOptions`](./RecordingOptions) are different from the previously 
available [`RecordingOptions`](https://github.com/infobip/infobip-rtc-js-1.x-deprecated/wiki/RecordingOptions) (1.x).

To determine the expected behaviour when combining any of these three elements, consult the 
[`Outcome of the recording`](https://www.infobip.com/docs/voice-and-video/webrtc#recordwebrtc-calls-features) table.

To access recording files, use the available [`API`](https://www.infobip.com/docs/api/channels/voice/calls/files-and-recordings/get-conferences-recordings)
or [`Portal`](https://portal.infobip.com/apps/voice/recording/conferences), passing [`call identifier`](./RoomCall#id) as the `callId` parameter.
