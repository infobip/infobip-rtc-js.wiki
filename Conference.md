* [`id()`](#id)
* [`leave()`](#leave)
* [`on(eventName: string, eventHandler: any)`](#on-conference)
* [`mute(shouldMute: boolean)`](#mute)
* [`muted()`](#muted)
* [`cameraVideo(cameraVideo: boolean): Promise<void>`](#cameraVideo)
* [`hasCameraVideo(): boolean`](#hasCameraVideo)
* [`screenShare(screenShare: boolean): Promise<void>`](#screenShare)
* [`hasScreenShare(): boolean`](#hasScreenShare)
* [`setAudioInputDevice(deviceId: string)`](#setAudioInputDevice)
* [`setVideoInputDevice(deviceId: string)`](#setVideoInputDevice)
\
\
<a name="id"></a>
## `id()`

### Description
Returns ID of a conference room, a unique identifier for every conference room on the Infobip RTC platform.

### Arguments
none

### Returns
*string* - Conference ID.

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let conference = infobipRTC.joinConference('conference-id', ConferenceOptions.builder().setAudio(true).build());
console.log('Conference ID: ' + conference.id());
```
\
\
<a name="leave"></a>
## `leave()`

### Description
Leave the conference, which ends up in `left` event on the side that left the conference, and all other participants in conference receive the `user-left` event.

### Arguments
none

### Returns
none

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let conference = infobipRTC.joinConference('conference-id', ConferenceOptions.builder().setAudio(true).build())
conference.leave();
```
\
\
<a name="on-conference"></a>
## `on(eventName, eventHandler)`

### Description
Here you can see how to configure event handler for conference events.

### Arguments
* `eventName`: *string* - Name of call event.
* `eventHandler`: *any* - Function that will be called when an event occurs. Exactly one parameter `event` with a predefined set of fields is passed to function as parameter.
    * `joined` - Fires when user joins the conference room. Other conference participants receive `user-joined` events in that case. It contains `stream` with audio media stream and `users` list with already joined users in the conference room:
        + event = {stream: streamObject, users: [[ConferenceUser](./ConferenceUser)]}
    * `left` - Fires when user leaves the conference room. Other conference participants receive `user-left` events in that case. It contains no fields:
        + event = {}
    * `error` - Fires whenever any error occurs. It contains no fields:
        + event = {}
    * `user-joined` - Fires when another user joins the conference room. It contains `user: ConferenceUser` field:
        + event = {user: [ConferenceUser](./ConferenceUser)}
    * `user-left` - Fires when another user leaves the conference room. It contains `user: ConferenceUser` field:
        + event = {user: [ConferenceUser](./ConferenceUser)}
    * `user-muted` - Fires when another user muted himself. It contains `user: ConferenceUser` field:
        + event = {user: [ConferenceUser](./ConferenceUser)}
    * `user-unmuted` - Fires when another user unmuted himself. It contains `user: ConferenceUser` field:
        + event = {user: [ConferenceUser](./ConferenceUser)}
    * `user-talking` - Fires when another user starts talking. It contains `user: ConferenceUser` field:
        + event = {user: [ConferenceUser](./ConferenceUser)}
    * `user-stopped-talking` - Fires when another user stops talking. It contains `user: ConferenceUser` field:
        + event = {user: [ConferenceUser](./ConferenceUser)}
    * `local-camera-video-added` - Fires when user turns on camera video. Other conference participants receive `user-camera-video-added` event in that case. It contains `stream` field with local video media stream:
        + event = {stream: streamObject}
    * `local-camera-video-updated` - Fires when user changes video input device. It contains `stream` field with local video media stream:
        + event = {stream: streamObject}
    * `local-camera-video-removed` - Fires when user turns off camera video. Other conference participants receive `user-camera-video-removed` event in that case. It contains no fields:
        + event = {}
    * `local-screenshare-added` - Fires when user starts sharing screen. Other conference participants receive `user-screenshare-added` event in that case. It contains `stream` field with local video media stream:
        + event = {stream: streamObject}
    * `local-screenshare-removed` - Fires when user stops sharing screen. Other conference participants receive `user-screenshare-removed` event in that case. It contains no fields:
        + event = {}
    * `user-camera-video-added` - Fires when another user turns on camera video. It contains user info and the `stream` with remote video media stream:
        + event = {user: [ConferenceUser](./ConferenceUser), stream: streamObject}
    * `user-camera-video-removed` - Fires when another user turns off camera video. It contains user info:
        + event = {user: [ConferenceUser](./ConferenceUser)}
    * `user-screenshare-added` - Fires when another user starts sharing screen. It contains user info and the `stream` with remote video media stream:
        + event = {user: [ConferenceUser](./ConferenceUser), stream: streamObject}
    * `user-screenshare-removed` - Fires when another user stops sharing screen. It contains user field:
        + event = {user: [ConferenceUser](./ConferenceUser)}


### Returns
none

### Example
Let's assume that we do have an audio HTML element with an id `conferenceAudio` and video HTML elements with ids `localVideo` and `localScreenShare`.

```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let conference = infobipRTC.joinConference('conference-demo', ConferenceOptions.builder().audio(true).video(false).build());

conference.on('joined', function(event) {
  $('#conferenceAudio').srcObject = event.stream;
  var users = event.users.map(user => user.identity).join(", ")
  console.log('You have joined the conference with ' + event.users.length + " more participants: " + users);
});
conference.on('left', function(event) {
  console.log('You have left the conference.');
});
conference.on('error', function(event) {
  console.log('Error!');
});
conference.on('user-joined', function(event) {
  console.log(event.user.identity + ' user joined.');
});
conference.on('user-left', function(event) {
  console.log(event.identity + ' user left.');
});
conference.on('user-muted', function(event) {
  console.log(event.identity + ' user muted himself.');
});
conference.on('user-unmuted', function(event) {
  console.log(event.identity + ' user unmuted himself.');
});
conference.on('local-camera-video-added', function (event) {
  $('#localVideo').srcObject = event.stream;
});
conference.on('local-camera-video-removed', function (event) {
  $('#localVideo').srcObject = null;
});
conference.on('local-screenshare-added', function (event) {
  $('#localScreenShare').srcObject = event.stream;
});
conference.on('local-screenshare-removed', function (event) {
  $('#localScreenShare').srcObject = null;
});
```

The next four events are fired when another user adds or removes the video or starts or stops sharing screen.
You should implement these event handlers in order to add and/or remove an HTML video element with a media stream.
```
conference.on('user-camera-video-added', function (event) { 
  // add a new HTML video element with id remoteVideo-event.identity
  $('#remoteVideo-' + event.identity).srcObject = event.stream;
});
conference.on('user-camera-video-removed', function (event) {
  // remove the HTML video element with id remoteVideo-event.identity
});
conference.on('user-screenshare-added', function (event) { 
  // add a new HTML video element with id remoteScreenShare-event.identity
  $('#remoteScreenShare-' + event.identity).srcObject = event.stream;
});
conference.on('user-screenshare-removed', function (event) {
  // remove the HTML video element with id remoteScreenShare-event.identity
});
```
\
\
<a name="mute"></a>
## `mute(shouldMute)`

### Description
Toggles mute option.

### Arguments
* `shouldMute`: *boolean* - Whether the audio of the conference participant should be muted after this action or not.

### Returns
none

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let conference = infobipRTC.joinConference('conference-demo', ConferenceOptions.builder().audio(true).video(false).build());

conference.on('joined', function(event) {
  conference.mute(true)
});
```
\
\
<a name="muted"></a>
## `muted()`

### Description
Returns information whether audio is muted or not.

### Arguments
none

### Returns
*boolean* - Is audio muted

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let conference = infobipRTC.joinConference('conference-demo', ConferenceOptions.builder().audio(true).video(false).build());

conference.on('joined', function(event) {
  conference.mute(true);
  let muted = conference.muted() ? "muted" : "not muted";
  console.log('Audio is ' + muted);
});
```
\
\
<a name="cameraVideo"></a>
## `cameraVideo(cameraVideo: boolean): Promise<void>`

### Description
Toggles the video option.

### Arguments
* `cameraVideo`: *boolean* - Whether video should be shown or not.

### Returns
[`Promise<void>`] - Promise that resolves to void.

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let conference = infobipRTC.joinConference('conference-demo', ConferenceOptions.builder().setAudio(true).build());

conference.on('joined', function(event) {
  conference.cameraVideo(true).then(() => resolve()).catch(() => reject());
});
```
\
\
<a name="hasCameraVideo"></a>
## `hasCameraVideo()`

### Description
Returns information whether the user turned on his video.

### Arguments
none

### Returns
*boolean* - Is video shown

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let conference = infobipRTC.joinConference('conference-demo', ConferenceOptions.builder().setAudio(true).build());

conference.on('joined', function(event) {
  conference.cameraVideo(true).then(() => resolve()).catch(() => reject());
  let hasCameraVideo = conference.hasCameraVideo() ? "on" : "off";
  console.log('Video is turned ' + hasCameraVideo);
});
```
\
\
<a name="screenShare"></a>
## `screenShare(screenShare: boolean): Promise<void>`

### Description
Toggles screenShare option.

### Arguments
* `screenShare`: *boolean* - Whether screen should be shared or not.

### Returns
[`Promise<void>`] - Promise that resolves to void.

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let conference = infobipRTC.joinConference('conference-demo', ConferenceOptions.builder().audio(true).video(false).build());

conference.on('joined', function(event) {
  conference.screenShare(true).then(() => resolve()).catch(() => reject());
});
```
\
\
<a name="hasScreenShare"></a>
## `hasScreenShare()`

### Description
Returns information whether the user is sharing the screen.

### Arguments
none

### Returns
*boolean* - Is screen being shared

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let conference = infobipRTC.joinConference('conference-demo', ConferenceOptions.builder().audio(true).video(false).build());

conference.on('joined', function(event) {
  conference.screenShare(true).then(() => resolve()).catch(() => reject());;
  let hasScreenShare = conference.hasScreenShare() ? "shared." : "not shared.";
  console.log('Screen is ' + hasScreenShare);
});
```
\
\
<a name="setAudioInputDevice"></a>
## `setAudioInputDevice(deviceId: string)`

### Description
Sets audio input device with given id to be used during the conference.

### Arguments
* deviceId: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Audio input device identifier

### Returns
none

### Examples

```
let conference = infobipRTC.joinConference('conference-demo', ConferenceOptions.builder().audio(true).video(false).build());
conference.on('joined', _ => {
    conference.setAudioInputDevice('audioDeviceId');
});
```
\
\
<a name="setVideoInputDevice"></a>
## `setVideoInputDevice(deviceId: string)`

### Description
Sets video input device with given id to be used during the conference.

### Arguments
* deviceId: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Video input device identifier

### Returns
none

### Examples

```
let conference = infobipRTC.joinConference('conference-demo', ConferenceOptions.builder().audio(true).video(true).build());
conference.on('joined', _ => {
    conference.setVideoInputDevice('videoDeviceId');
});
```
