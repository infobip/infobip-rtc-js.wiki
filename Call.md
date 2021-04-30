* [`id()`](#id)
* [`correlationId()`](#correlationId)
* [`hangup()`](#hangup)
* [`on(event: string, eventHandler: any)`](#on-call)
* [`mute(shouldMute: boolean)`](#mute)
* [`screenShare(screenShare: boolean)`](#shareScreen)
* [`hasScreenShare(): boolean`](#hasScreenShare)
* [`sendDTMF(dtmf: string)`](#sendDTMF)
* [`status()`](#status)
* [`muted()`](#muted)
* [`duration()`](#duration)
* [`startTime()`](#startTime)
* [`endTime()`](#endTime)
* [`establishTime()`](#establishTime)
* [`source()`](#source)
* [`destination()`](#destination)
* [`localVideo(localVideo: boolean)`](#localVideo)
* [`hasLocalVideo()`](#hasLocalVideo)
* [`hasRemoteVideo()`](#hasRemoteVideo)
* [`getRecordingOptions(): RecordingOptions`](#getRecordingOptions)
* [`setAudioInputDevice(deviceId: string)`](#setAudioInputDevice)
* [`setVideoInputDevice(deviceId: string)`](#setVideoInputDevice)
* [`cameraOrientation(): CameraOrientation`](#cameraOrientation)
* [`setCameraOrientation(cameraOrientation: CameraOrientation)`](#setCameraOrientation)
\
\
<a name="id"></a>
## `id()`

### Description
Returns ID of a call, unique identifier for every call on Infobip RTC platform.

### Arguments
none

### Returns
*string* - Call ID.

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');
console.log('Call ID: ' + call.id());
```
\
\
<a name="correlationId"></a>
## `correlationId(): string`

### Description
Returns unique conversation identifier shared for every call leg included in single conversation.


### Arguments
none

### Returns
*string* - Correlation ID.

### Example
```
let call = infobipRTC.call('Alice');
console.log('Correlation ID: ' + call.correlationId());
```
\
\
<a name="hangup"></a>
## `hangup()`

### Description
Hangs up call, which ends up in both parties receiving `hangup` event, after the hangup is processed by Infobip WebRTC platform.

### Arguments
none

### Returns
none

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');
call.on('established', function() {
    call.hangup();
});
```
\
\
<a name="on-call"></a>
## `on(eventName, eventHandler)`

### Description
Here you can see how to configure event handler for call events.

### Arguments
* `eventName`: *string* - Name of call event. Allowed values are: `established`, `hangup`, `updated`, `error`, `ringing`, `early-media`, `network-quality-changed` and `remote-network-quality-changed`. `ringing` and `early-media` are for `OutgoingCall` only.
`early-media` is used for phone number calls only. It is emitted when other side is sending ringback tone.
* `eventHandler`: *any* - Function that will be called when event occurs. Exactly one parameter, `event`,  is passed to function, when event occurs.
  For every event, there is set of fields that parameter will contain.
  * `established` - Contains localStream and remoteStream fields (media streams of both parties of the call).
  * `updated` - Contains localStream and remoteStream fields (media streams of both parties of the call).
  * `hangup` - Contains status field (instance of HangupStatus class, describing reason why call was hung up).
  * `error` - One of the ErrorCode, enum that helps you identify which error occurred.
  * `ringing` - Contains no fields.
  * `early-media` - Contains localStream and remoteStream fields (media streams of both parties of the call).
  * `network-quality-changed` - Contains a [`NetworkQuality`](./NetworkQuality) enum value which corresponds to the local network quality
  * `remote-network-quality-changed` - Contains a [`NetworkQuality`](./NetworkQuality) enum value which corresponds to the remote network quality

### Returns
none

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');
call.on('established', function() {
    console.log('Established!')
});
```
\
\
<a name="onUpdated"></a>
## `on("updated", eventHandler)`

### Description
This is one of the call event handlers explained above. 
This event might fire only during the call, when some change on local or remote stream, video or audio, occurs.
In that case, both call participants should be informed. 

The second parameter, eventHandler, is a function that will be called when the event is fired. 
It has exactly one parameter, event, with two fields, localStream and remoteStream. These are media streams of both parties of the call. 

For example, when someone toggles video or toggles sharing the screen:
* In an audio call, when a local participant starts sending video or starts sharing the screen, he should display the localStream received in this event, and a remote participant should start displaying the remoteStream received in this event.  
* In a video call, in case of starting to share the screen, the local participant should display the localStream received in this event, while remote participant should not adjust anything, as it was already displaying remoteStream. 

### Arguments
* `eventName`: *string* - This parameter is always the name of this call event, "updated".
* `eventHandler`: *any* - Function that will be called when event occurs. Its parameter contains localStream and remoteStream fields (media streams of both parties of the call).

### Returns
none

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');

call.on('updated', function onUpdated(event) {
    console.log('Remote stream:' + event.remoteStream);
    console.log('Local stream:' + event.localStream);
});
```
\
\
<a name="mute"></a>
## `mute(shouldMute)`

### Description
Toggles mute option.

### Arguments
* `shouldMute`: *boolean* - Whether call should be muted after action or not.

### Returns
none

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');
call.on('established', function() {
    call.mute(true);
});
```
\
\
<a name="shareScreen"></a>
## `screenShare(screenShare)`

### Description

Toggles sharing the screen during the call.

At the moment when one call participant toggle sharing his screen, 
['updated' call event](#onUpdated) is triggered on both call participants.

This method is not available in mobile versions of browsers.

### Arguments
* `screenShare`: *boolean* - If you want to start sharing screen, you should pass `true`. If you want to stop sharing the screen, use `false`.

### Returns
none

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');
call.on('established', function() {
    call.screenShare(true);
});
```
\
\
<a name="hasScreenShare"></a>
## `hasScreenShare(): boolean`

### Description
Returns true if screen is being shared with remote peer, else false.


### Arguments
none

### Returns
*boolean* - Whether screen is being shared with remote peer or not

### Example
```
let call = infobipRTC.call('alice');
call.on('established', _ => {
    console.log(`Screen is being shared: ${call.hasScreenShare()}`);
});
```
\
\
<a name="sendDTMF"></a>
## `sendDTMF(dtmf)`

### Description
Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments
* `dtmf`: *string* - One of the allowed DTMF characters (digits from `0` to `9`, `*` and `#`).

### Returns
none

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');
call.on('established', function() {
    call.sendDTMF('1');
});
```
\
\
<a name="status"></a>
## `status()`

### Description
Returns current call status.

### Arguments
none

### Returns
[`CallStatus`](./CallStatus) - Call status.

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');
console.log('Call status: ' + call.status());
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
let call = infobipRTC.call('Alice');
call.on('established', function() {
    call.mute(true);
    let muted = call.muted() ? "muted" : "not muted";
    console.log('Audio is ' + muted);
});
```
\
\
<a name="duration"></a>
## `duration()`

### Description
Returns call duration in seconds calculated from the time call was established. Initially, duration is 0.

### Arguments
none

### Returns
*number* - Call duration

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');
call.on('hangup', function() {
    let durationInSeconds = call.duration();
    let seconds = ('0' + Math.floor(durationInSeconds % 60)).slice(-2);
    let minutes = ('0' + (Math.floor(durationInSeconds / 60) % 60)).slice(-2);
    let hours = ('0' + Math.floor(durationInSeconds / 3600)).slice(-2);
    console.log('Duration: ' + hours + ':' + minutes + ':' + seconds);
});
```
\
\
<a name="startTime"></a>
## `startTime()`

### Description
Returns time when the call started (but not yet established). Initially, startTime is undefined.

### Arguments
none

### Returns
*Date* - Time when the call started

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');
console.log('Start time: ' + call.startTime());
```
\
\
<a name="endTime"></a>
## `endTime()`

### Description
Returns time when the call finished. Initially, endTime is undefined.

### Arguments
none

### Returns
*Date* - Time when the call finished

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');

call.on('established', function() {
    call.hangup();
});

call.on('hangup', function() {
    console.log('End time: ' + call.endTime());
});
```
\
\
<a name="establishTime"></a>
## `establishTime()`

### Description
Returns time when the call was established. Initially, establishTime is undefined.

### Arguments
none

### Returns
*Date* - Time when the call was established

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let call = infobipRTC.call('Alice');
call.on('established', function() {
    console.log('Establish time: ' + call.establishTime());
});
```
\
\
<a name="source"></a>
## `source()`

### Description
Returns User who originated call.

### Arguments
none

### Returns
[`User`](./User) - User who originated call.

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-call', function(incomingCallEvent) {
    const incomingCall = incomingCallEvent.incomingCall;
    console.log(incomingCall.destination().identity + ' received incoming call from:  ' + incomingCall.source().identity);
});
```
\
\
<a name="destination"></a>
## `destination()`

### Description
Returns destination User which was called.

### Arguments
none

### Returns
[`User`](./User) - Destination to which call was placed.

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let outgoingCall = infobipRTC.call('Alice');
console.log(outgoingCall.source().identity + ' is calling  ' + outgoingCall.destination().identity);
```
\
\
<a name="localVideo"></a>
## `localVideo(localVideo: boolean)`

### Description
Toggles whether local video should be enabled or not. For video calls it is enabled by default.


### Arguments
*boolean* - Whether local video should be enabled or not.

### Returns
none

### Example
```
let call = infobipRTC.call('alice');
call.on('established', _ => {
    call.localVideo(true);
});
```
\
\
<a name="hasLocalVideo"></a>
## `hasLocalVideo()`

### Description
Returns information whether the current call has local video or not.

### Arguments
none

### Returns
*boolean* - Call has local video

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let callOptions = CallOptions.builder().setVideo(true).build();
let outgoingCall = infobipRTC.call('Alice', callOptions);
let callType = outgoingCall.hasLocalVideo() ? 'video' : 'audio';
console.log('Making ' + callType + ' outgoing call.');
```
\
\
<a name="hasRemoteVideo"></a>
## `hasRemoteVideo()`

### Description
Returns information whether the current call has remote video or not.

### Arguments
none

### Returns
*boolean* - Call has remote video

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.on('incoming-call', function(incomingCallEvent) {
    let incomingCall = incomingCallEvent.incomingCall;
    let callType = incomingCall.hasRemoteVideo() ? 'video' : 'audio';
    console.log('Received ' + callType + ' incoming call.');
});
```
\
\
<a name="getRecordingOptions"></a>
## `getRecordingOptions(): RecordingOptions`

### Description
Returns call recording options indicating whether audio and / or video stream is being recorded.


### Arguments
none

### Returns
[`RecordingOptions`](./RecordingOptions) - Recording options.

### Example
```
let call = infobipRTC.call('alice');
call.on('established', _ => {
    console.log(`Call audio is being recorded: ${call.getRecordingOptions().audio()}`);
});
```
\
\
<a name="setAudioInputDevice"></a>
## `setAudioInputDevice(deviceId: string)`

### Description
Sets audio input device with given id to be used during the call.

### Arguments
* deviceId: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Audio input device identifier

### Returns
none

### Examples

```
let call = infobipRTC.call('alice');
call.on('established', _ => {
    call.setAudioInputDevice('audioDeviceId');
});
```
\
\
<a name="setVideoInputDevice"></a>
## `setVideoInputDevice(deviceId: string)`

### Description
Sets video input device with given id to be used during the call.

### Arguments
* deviceId: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Video input device identifier

### Returns
none

### Examples

```
let call = infobipRTC.call('alice', CallOptions.Builder.setVideo(true).build());
call.on('established', _ => {
    call.setVideoInputDevice('videoDeviceId');
});
```
\
\
<a name="cameraOrientation"></a>
## `cameraOrientation()`

### Description
Get current camera orientation. 

### Arguments
none

### Returns
[`CameraOrientation`](./CameraOrientation) - Camera Orientation

### Example
```
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build();
let callOptions = CallOptions.builder().setVideo(true).setVideoOptions(videoOptions).build();
let call = infobipRTC.call('alice', callOptions);
console.log('Camera orientation is: %s', call.cameraOrientation());
```
\
\
<a name="setCameraOrientation"></a>
## `setCameraOrientation(cameraOrientation)`

### Description
Change local camera video orientation.

### Arguments
[`CameraOrientation`](./CameraOrientation) - Camera orientation.

### Returns
none

### Example
```
let call = infobipRTC.call('alice', CallOptions.Builder.setVideo(true).build());
call.on('established', _ => {
    call.setCameraOrientation(CameraOrientation.BACK);
});
```
