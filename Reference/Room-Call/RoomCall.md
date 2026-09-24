- [`id(): string`](#id)
- [`options(): RoomCallOptions`](#options)
- [`customData(): CustomData`](#custom-data)
- [`name(): string`](#name)
- [`status(): CallStatus`](#status)
- [`duration(): number`](#duration)
- [`joinTime(): Date`](#join-time)
- [`leaveTime(): Date`](#leave-time)
- [`mute(shouldMute: boolean): Promise<void>`](#mute)
- [`muted(): boolean`](#muted)
- [`pauseIncomingVideo(): void`](#pause-incoming-video)
- [`resumeIncomingVideo(): void`](#resume-incoming-video)
- [`sendDTMF(dtmf: string): Promise<void>`](#send-dtmf)
- [`cameraVideo(cameraVideo: boolean): Promise<void>`](#camera-video)
- [`hasCameraVideo(): boolean`](#has-camera-video)
- [`stopVideo(): Promise<void>`](#stop-video)
- [`screenShare(screenShare: boolean): Promise<void>`](#screen-share)
- [`startScreenShare(displayOptions?: DisplayOptions): Promise<void>`](#start-screen-share)
- [`stopScreenShare(): Promise<void>`](#stop-screen-share)
- [`hasScreenShare(): boolean`](#has-screen-share)
- [`setAudioInputDevice(deviceId: string): Promise<void>`](#set-audio-input-device)
- [`setVideoInputDevice(deviceId: string): Promise<void>`](#set-video-input-device)
- [`audioFilter(): AudioFilter`](#audio-filter)
- [`setAudioFilter(audioFilter: AudioFilter): Promise<void>`](#set-audio-filter)
- [`clearAudioFilter(): Promise<void>`](#clear-audio-filter)
- [`videoFilter(): VideoFilter`](#video-filter)
- [`setVideoFilter(videoFilter: VideoFilter): Promise<void>`](#set-video-filter)
- [`clearVideoFilter(): Promise<void>`](#clear-video-filter)
- [`localCapturer(): LocalCapturer`](#local-capturer)
- [`serverCapturer(): ServerCapturer`](#server-capturer)
- [`dataChannel(): DataChannel`](#data-channel)
- [`cameraOrientation(): CameraOrientation`](#camera-orientation)
- [`setCameraOrientation(cameraOrientation: CameraOrientation): Promise<void>`](#set-camera-orientation)
- [`setAudioQualityMode(audioQualityMode: AudioQualityMode): void`](#set-audio-quality-mode)
- [`audioQualityMode(): AudioQualityMode`](#audio-quality-mode)
- [`leave(): void`](#leave)
- [`on(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#on)
- [`removeListener(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#remove-listener)

\
\
<a id="id"></a>

## `id()`

### Description

Returns a unique room call identifier on Infobip RTC platform.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Call ID.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
console.log(`Room call ID: ${roomCall.id()}`);
```

\
\
<a id="options"></a>

## `options()`

### Description

Returns the options this room call was started with.

### Arguments

- `none`

### Returns

- [`RoomCallOptions`](./RoomCallOptions) - Options that this room call was started with.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
console.log(`Room call options: ${JSON.stringify(roomCall.options())}`);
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
let roomCallOptions = RoomCallOptions.builder().setCustomData({'city': 'New York'}).build();
let roomCall = infobipRTC.joinRoom('test_room', roomCallOptions);
console.log(`Custom data: ${JSON.stringify(roomCall.customData())}`);
```

\
\
<a id="name"></a>

## `name()`

### Description

Returns the name of the room.

### Arguments

- `none`

### Returns

- [`string`](./https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name of the room.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
console.log(`Room name: ${roomCall.name()}`)
```

\
\
<a id="status"></a>

## `status()`

### Description

Returns current status of the room call.

### Arguments

- `none`

### Returns

- [`CallStatus`](./CallStatus) - Call status.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
console.log(`Status: ${roomCall.status()}`);
```

\
\
<a id="duration"></a>

## `duration()`

### Description

Returns the duration of the room call in seconds calculated from the time the room was joined. Initially, duration is 0.

### Arguments

- `none`

### Returns

- [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Room call duration in
  seconds.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room');
roomCall.on('hangup', _ => {
    let durationInSeconds = roomCall.duration();
    let seconds = `${String(Math.floor(durationInSeconds % 60)).padStart(2, '0')}`;
    let minutes = `${String(Math.floor(durationInSeconds / 60) % 60).padStart(2, '0')}`;
    let hours = `${String(Math.floor(durationInSeconds / 3600)).padStart(2, '0')}`;

    console.log(`Duration: ${hours}:${minutes}:${seconds}`);
});
```

\
\
<a id="join-time"></a>

## `joinTime()`

### Description

Returns the time when the participant joined the room.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) - Time when the 
  participant joined the room.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    console.log(`Join time: ${roomCall.joinTime()}`);
});
```

\
\
<a id="leave-time"></a>

## `leaveTime()`

### Description

Returns the time when the participant left the room.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) - Time when the
  participant left the room.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_LEFT, _ => {
    console.log(`Leave time: ${roomCall.leaveTime()}`);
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
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
  roomCall.mute(true)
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
let roomCall = infobipRTC.roomCall('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    roomCall.mute(true);
    let muted = roomCall.muted() ? "muted" : "not muted";
    console.log(`Audio is ${muted}`);
});
```

\
\
<a id="pause-incoming-video"></a>

## `pauseIncomingVideo()`

### Description

Stop receiving the video media of other room participants.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    document.addEventListener("visibilitychange", () => {
        if (document.visibilityState !== 'visible') {
            console.log('Browser lost focus, stop showing remote video media.');
            roomCall.pauseIncomingVideo()
                .catch(error => console.log(`Error: ${error}`));
        }
    });
});
```

\
\
<a id="resume-incoming-video"></a>

## `resumeIncomingVideo()`

### Description

Start receiving the video media of other room participants.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    document.addEventListener("visibilitychange", () => {
        if (document.visibilityState === 'visible') {
            console.log('Browser regained focus, showing remote video media.');
            roomCall.resumeIncomingVideo()
                .catch(error => console.log(`Error: ${error}`));
        }
    });
});
```

\
\
<a id="send-dtmf"></a>

## `sendDTMF(dtmf)`

### Description

Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments

- `dtmf`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  One of the allowed DTMF characters:
  - digits: `0` to `9`
  - letters: `A` to `D`
  - symbols: `*` and `#`

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().builder());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    roomCall.sendDTMF('1')
        .catch(error => console.log(`Error: ${error}`));
});
```

\
\
<a id="camera-video"></a>

## `cameraVideo(cameraVideo)`

### Description

Controls whether the local camera video should be enabled.

### Arguments

- `cameraVideo`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  Whether local camera video should be enabled.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    roomCall.cameraVideo(true)
        .catch(error => console.log(`Error: ${error}`));
});
```

\
\
<a id="has-camera-video"></a>

## `hasCameraVideo()`

### Description

Returns whether the local camera video is enabled.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - `true` if the
  room call has local camera video, otherwise `false`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCallOptions = RoomCallOptions.builder().setVideo(true).build();
let roomCall = infobipRTC.joinRoom('test_room', roomCallOptions);
console.log(`Joining room ${roomCall.hasLocalVideo() ? 'with' : 'without'} video.`);
```

\
\
<a id="stop-video"></a>

## `stopVideo()`

### Description

Turns off all currently opened local video streams, including camera and screen share. If only one of these is currently active, only the active stream is closed. If no video streams are active, nothing happens.

After the local video streams are stopped, the call will emit [`camera-video-removed`](./CallsApiEvent#camera-video-removed) and/or [`screen-share-removed`](./CallsApiEvent#screen-share-removed) events so the UI can react accordingly.

### Arguments

- `none`

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setVideo(true).build());

roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    // Stop all local video streams (camera and screen share)
    roomCall.stopVideo()
        .catch(error => console.log(`Error: ${error}`));
});

roomCall.on(CallsApiEvent.CAMERA_VIDEO_REMOVED, _ => {
    console.log('Local camera video stopped');
});

roomCall.on(CallsApiEvent.SCREEN_SHARE_REMOVED, _ => {
    console.log('Local screen share stopped');
});
```

\
\
<a id="screen-share"></a>

## `screenShare(screenShare)`

> **_Please note that this method is being deprecated. Instead, You can use the [`startScreenShare`](#start-screen-share) and [`stopScreenShare`](#stop-screen-share) methods._**

### Description

Toggles sharing the screen during the room call.

After one participant in the call starts sharing their screen, the `screen-share-added` event will be triggered on their side, and `participant-screen-share-added` event will be triggered for other participants in the call.
After one participant in the call stops sharing their screen, the `screen-share-removed` event will be triggered on their side, and `participant-screen-share-removed` event will be triggered for other participants in the call.

This method is not available in mobile versions of browsers.

### Arguments

- `screenShare`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  Controls whether the screen sharing should be started or stopped.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    roomCall.screenShare(true)
        .catch(error => console.log(`Error: ${error}`));
});
roomCall.on(CallsApiEvent.SCREEN_SHARE_ADDED, _ => {
    console.log('Started sharing screen');
})
```

\
\
<a id="start-screen-share"></a>

## `startScreenShare(displayOptions)`

### Description

Starts sharing the screen during the call and optionally provides the ability to control surfaces which can be shared.

After one participant in the call starts sharing their screen, the `screen-share-added` event will be triggered on their side, and `participant-screen-share-added` event will be triggered for other participants in the call.

This method is not available in mobile versions of browsers.

Additionally, screenshare control is not available on all web browsers. Before attempting to use this feature, please consult the [`browser compatibility table`](https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackSettings/displaySurface#browser_compatibility).

### Arguments

- `displayOptions`: [`DisplayOptions`](./DisplayOptions) -
  Optional argument which provides control over surfaces that can be shared during the call.
  If not provided, no restrictions on display surfaces that can be shared are set.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
let displayOptions: DisplayOptions = {allowedDisplayOptions: ['window', 'monitor']}
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
  roomCall.startScreenShare(displayOptions)
      .catch(error => console.log(`Error: ${error}`));
});
roomCall.on(CallsApiEvent.SCREEN_SHARE_ADDED, _ => {
    console.log('Started sharing screen');
})
```

\
\
<a id="stop-screen-share"></a>

## `stopScreenShare()`

### Description

Stops sharing the screen during the call.

After one participant in the call stops sharing their screen, the `screen-share-removed` event will be triggered on their side, and `participant-screen-share-removed` event will be triggered for other participants in the call.

This method is not available in mobile versions of browsers.

### Arguments

- `none`

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.SCREEN_SHARE_ADDED, _ => {
  roomCall.stopScreenShare()
      .catch(error => console.log(`Error: ${error}`));
});
roomCall.on(CallsApiEvent.SCREEN_SHARE_REMOVED, _ => {
    console.log('Stopped sharing screen');
})
```

\
\
<a id="has-screen-share"></a>

## `hasScreenShare()`

### Description

Returns information whether screen is being shared with remote peer.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - `true` if
  screen is being shared, otherwise `false`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ESTABLISHED, _ => {
    roomCall.screenShare(true)
        .catch(error => console.log(`Error: ${error}`));
});
roomCall.on(CallsApiEvent.SCREEN_SHARE_ADDED, _ => {
    if (roomCall.hasScreenShare()) {
        console.log('Sharing screen...');
    }
})
```

\
\
<a id="set-audio-input-device"></a>

## `setAudioInputDevice(deviceId)`

### Description

Sets the audio input device with the given id to be used during the room call.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Audio input device identifier.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    roomCall.setAudioInputDevice('audioDeviceId')
        .catch(error => console.log(`Error: ${error}`));
});
```

\
\
<a id="set-video-input-device"></a>

## `setVideoInputDevice(deviceId)`

### Description

Sets the video input device with the given id to be used during the room call.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Video input device identifier.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setVideo(true).build());
roomCall.on(CallsApiEvent.ESTABLISHED, _ => {
    roomCall.setVideoInputDevice('videoDeviceId')
        .catch(error => console.log(`Error: ${error}`));
});
```

\
\
<a id="audio-filter"></a>

## `audioFilter()`

### Description

Returns the audio filter being used during the room call.

### Arguments

- `none`

### Returns

- [`AudioFilter`](./AudioFilter) - An object instance which implements the `AudioFilter` interface.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.setAudioFilter(createAudioFilterImplementation());
let audioFilter = roomCall.audioFilter();
```

\
\
<a id="set-audio-filter"></a>

## `setAudioFilter(audioFilter)`

### Description

Sets the audio filter to be used during the room call.
Passing `null` will remove and release any already existing audio filter.

### Arguments

- `audioFilter`: [`AudioFilter`](./AudioFilter) - An object instance which implements the `AudioFilter` interface.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves once the filter has been applied to the current audio stream.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
let audioFilter = createAudioFilterImplementation();
roomCall.setAudioFilter(audioFilter);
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
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
let audioFilter = createAudioFilterImplementation();
roomCall.setAudioFilter(audioFilter);

roomCall.clearAudioFilter();
```

\
\
<a id="video-filter"></a>

## `videoFilter()`

### Description

Returns the video filter being used during the room call.

### Arguments

- `none`

### Returns

- [`VideoFilter`](./VideoFilter) - An object instance which implements the `VideoFilter` interface.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setVideo(true).build());
roomCall.setVideoFilter(createVideoFilterImplementation());
let videoFilter = roomCall.videoFilter();
```

\
\
<a id="set-video-filter"></a>

## `setVideoFilter(videoFilter)`

### Description

Sets the video filter to be used during the video room call.
Passing `null` will remove and release any already existing video filter.

### Arguments

- `videoFilter`: [`VideoFilter`](./VideoFilter) - An object instance which implements the `VideoFilter` interface.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves once the filter has been applied to the current video stream.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setVideo(true).build());
let videoFilter = createVideoFilterImplementation();
roomCall.setVideoFilter(videoFilter);
```

\
\
<a id="clear-video-filter"></a>

## `clearVideoFilter()`

### Description

Convenience method that is used to remove the video filter if it is present.

### Arguments

- `none`

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves once the filter has been removed.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setVideo(true).build());
let videoFilter = createVideoFilterImplementation();
roomCall.setVideoFilter(videoFilter);

roomCall.clearVideoFilter();
```

\
\
<a id="local-capturer"></a>

## `localCapturer()`

### Description

Gets an instance of [`LocalCapturer`](./LocalCapturer), which can be used to take screenshots of participant's videos
and download them directly to the machine.

### Arguments

- `none`

### Returns

- [`LocalCapturer`](./LocalCapturer) - Returns an instance of a capturer used for storing screenshots locally.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setVideo(true).build());
let identity = "capture_test_identity";
let videoType = VideoType.CAMERA;

// we take a screenshot of the participant's camera, and download it to the local machine as a `.png` file
roomCall.localCapturer().takeScreenshot(identity, videoType)
    .then(url => {
        const link = document.createElement('a');
        link.download = `${identity}_${videoType.toString().toLowerCase()}.png`;
        link.href = url;
        link.click();
        link.remove();
    });
```

\
\
<a id="server-capturer"></a>

## `serverCapturer()`

### Description

Gets an instance of [`ServerCapturer`](./ServerCapturer), which is used to upload screenshots of participants' videos to the cloud.
These screenshots can subsequently be retrieved using the [WebRTC Files API](https://www.infobip.com/docs/api/channels/webrtc-calls/webrtc).

### Arguments

- `none`

### Returns

- [`ServerCapturer`](./ServerCapturer) - Returns an instance of a capturer used for uploading screenshots to the cloud.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setVideo(true).build());
let identity = "capture_test_identity";
let videoType = VideoType.SCREENSHARE;

// we take a screenshot of the participant's screen share, which is directly uploaded to the server (cloud)
applicationCall.serverCapturer().takeScreenshot(identity, videoType)
    .then(fileResponse => {
        console.log(`Screenshot uploaded to the server with id: ${fileResponse.id}, and name: ${fileResponse.name}`);
    }).catch(err => {
        console.log("There was an error uploading a screenshot to the server!");
    });
```

\
\
<a id="data-channel"></a>

## `dataChannel()`

### Description

Gets an instance of [`DataChannel`](./DataChannel), that should be used to send and receive data during the current
room call.

### Arguments

- `none`

### Returns

- [`DataChannel`](./DataChannel) - Returns an instance of a data channel.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCalOptions.builder().setDataChannel(true).build());

roomCall.dataChannel().send("Hello world!")
    .then(id => {
        console.log(`Sent text with id: ${id}.`)
    });
```

\
\
<a id="camera-orientation"></a>

## `cameraOrientation()`

### Description

Returns current camera orientation.

### Arguments

- `none`

### Returns

- [`CameraOrientation`](./CameraOrientation) - Enum value which corresponds to the camera orientation.

### Example

```javascript
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build();
let roomCallOptions = RoomCallOptions.builder().setVideo(true).setVideoOptions(videoOptions).build();
let roomCall = infobipRTC.joinRoom('test_room', roomCallOptions);
console.log(`Camera orientation is: ${roomCall.cameraOrientation()}`);
```

\
\
<a id="set-camera-orientation"></a>

## `setCameraOrientation(cameraOrientation)`

### Description

Sets a local camera orientation to the given enum value.

### Arguments

- [`CameraOrientation`](./CameraOrientation) - Enum value which corresponds to the camera orientation.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let call = infobipRTC.joinRoom('test_room', RoomCallOptions.builder.setVideo(true).build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    roomCall.setCameraOrientation(CameraOrientation.BACK)
        .catch(error => console.log(`Error: ${error}`));
});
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
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
  roomCall.setAudioQualityMode(AudioQualityMode.LOW_DATA)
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
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
console.log(`Audio quality mode: ${roomCall.audioQualityMode()}`);
```

\
\
<a id="leave"></a>

## `leave()`

### Description

Leaves the room call, and results in receiving
a [`CallsApiEvent.ROOM_LEFT`](./CallsApiEvent#room-left) event from the Infobip's platform.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
roomCall.on(CallsApiEvent.ROOM_JOINED, _ => {
    roomCall.leave();
});
```

\
\
<a id="on"></a>

## `on(eventName, eventHandler)`

### Description

Configures the event handler for room call events.

### Arguments

- `eventName`: [`CallsApiEvent`](./CallsApiEvent) -
  Name of the received event.
- `eventHandler`: `CallsEventHandlers` - Function that will be called when specified event occurs, with exactly one parameter being
  passed to the function containing event information. Depending on the event, the passed parameter will contain a set
  of fields that will describe the event, namely:

  - [`ROOM_JOINED`](./CallsApiEvent#room-joined) - Data containing room call information is
    received in the event object. It contains room call id, room name, array of [`Participant`](./Participant) objects
    representing the participants that are already in the room call, and the
    [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object representing the media in
    the room call.

      ```javascript
      event = { id: string, name: string, participants: Participant[], stream: MediaStream }
      ```

  - [`ROOM_LEFT`](./CallsApiEvent#room-left) - A received [`ErrorCode`](./ErrorCode) object provides details about the 
    reason for the participant leaving the call, along with a [`TotalMediaStats`](./TotalMediaStats) object that offers 
    a comprehensive summary of the call's audio statistics.

      ```javascript
      event = { errorCode: ErrorCode, totalMediaStats: TotalMediaStats }
      ```

  - [`ERROR`](./CallsApiEvent#error) - A received [`ErrorCode`](./ErrorCode) object provides details about the reason
    for the error occurrence.

      ```javascript
      event = { errorCode: ErrorCode }
      ```

  - [`CAMERA_VIDEO_ADDED`](./CallsApiEvent#camera-video-added) -
    A [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object representing the media in
    the call is received in the event object.

      ```javascript
      event = { stream: MediaStream }
      ```

  - [`CAMERA_VIDEO_UPDATED`](./CallsApiEvent#camera-video-updated) -
    A [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object representing the media in
    the call is received in the event object.

      ```javascript
      event = { stream: MediaStream }
      ```

  - [`CAMERA_VIDEO_REMOVED`](./CallsApiEvent#camera-video-removed) - No additional data is provided in the
    event object.

      ```javascript
      event = {}
      ```

  - [`SCREEN_SHARE_ADDED`](./CallsApiEvent#screen-share-added) -
    A [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object representing the media in
    the call is received in the event object.

      ```javascript
      event = { stream: MediaStream }
      ```

  - [`SCREEN_SHARE_REMOVED`](./CallsApiEvent#screen-share-removed) - A [`VideoRemovalReason`](./VideoRemovalReason) enum
    value giving additional info on the reason for removing the screen share.

      ```javascript
      event = { reason: VideoRemovalReason }
      ```

  - [`PARTICIPANT_JOINING`](./CallsApiEvent#participant-joining) - A [`Participant`](./Participant)
    object representing the participant joining the roomCall.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_JOINED`](./CallsApiEvent#participant-joined) - A [`Participant`](./Participant)
    object representing the participant that joined the roomCall.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_MUTED`](./CallsApiEvent#participant-muted) - A [`Participant`](./Participant)
    object representing the participant that was muted.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_UNMUTED`](./CallsApiEvent#participant-unmuted) - A [`Participant`](./Participant)
    object representing the participant that was unmuted.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_DEAF`](./CallsApiEvent#participant-deaf) - A [`Participant`](./Participant)
    object representing the participant that was deafened.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_UNDEAF`](./CallsApiEvent#participant-undeaf) - A [`Participant`](./Participant)
    object representing the participant that was undeafened.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_BLINDED`](./CallsApiEvent#participant-blinded) - A [`Participant`](./Participant)
    object representing the participant that was blinded.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_UNBLINDED`](./CallsApiEvent#participant-unblinded) - A [`Participant`](./Participant)
    object representing the participant that was unblinded.

      ```javascript
      event = { participant: Participant }
      ```

  - [`TALKING_WHILE_MUTED`](./CallsApiEvent#talking-while-muted) - No additional data is provided in the
    event object.

      ```javascript
      event = {}
      ```

  - [`STARTED_TALKING`](./CallsApiEvent#started-talking) - No additional data is provided in the
    event object.

      ```javascript
      event = {}
      ```

  - [`STOPPED_TALKING`](./CallsApiEvent#stopped-talking) - No additional data is provided in the
    event object.

      ```javascript
      event = {}
      ```

  - [`PARTICIPANT_STARTED_TALKING`](./CallsApiEvent#participant-started-talking) -
    A [`Participant`](./Participant) object representing the participant that started talking.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_STOPPED_TALKING`](./CallsApiEvent#participant-stopped-talking) -
    A [`Participant`](./Participant) object representing the participant that stopped talking.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_LEFT`](./CallsApiEvent#participant-left) - A [`Participant`](./Participant)
    object representing the participant that left the roomCall.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_CAMERA_VIDEO_ADDED`](./CallsApiEvent#participant-camera-video-added) -
    A [`Participant`](./Participant) and [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream)
    object representing the participant and their camera video stream.

      ```javascript
      event = { participant: Participant, stream: MediaStream }
      ```

  - [`PARTICIPANT_CAMERA_VIDEO_REMOVED`](./CallsApiEvent#participant-camera-video-removed) -
    A [`Participant`](./Participant) object representing the participant that removed their camera video.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_SCREEN_SHARE_ADDED`](./CallsApiEvent#participant-screen-share-added) -
    A [`Participant`](./Participant) and [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream)
    object representing the participant and their screen share stream.

      ```javascript
      event = { participant: Participant, stream: MediaStream }
      ```

  - [`PARTICIPANT_SCREEN_SHARE_REMOVED`](./CallsApiEvent#participant-screen-share-removed) -
    A [`Participant`](./Participant) object representing the participant that removed their screen share.

      ```javascript
      event = { participant: Participant }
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

  - [`PARTICIPANT_DISCONNECTED`](./CallsApiEvent#participant-disconnected) -
    A [`Participant`](./Participant) object representing the participant that disconnected.

      ```javascript
      event = { participant: Participant }
      ```

  - [`PARTICIPANT_RECONNECTED`](./CallsApiEvent#participant-reconnected) -
    A [`Participant`](./Participant) object representing the participant that reconnected.

      ```javascript
      event = { participant: Participant }
      ```

  - [`NETWORK_QUALITY_CHANGED`](./CallsApiEvent#network-quality-changed) - An event containing a 
    [NetworkQuality](./NetworkQuality) and a [CurrentMediaStats](./CurrentMediaStats) objects that provides details on the 
    network quality of a local participant and its corresponding media stats.

      ```javascript
      event = { networkQuality: NetworkQuality, currentMediaStats: CurrentMediaStats }
      ```

  - [`PARTICIPANT_NETWORK_QUALITY_CHANGED`](./CallsApiEvent#participant-network-quality-changed) - An event containing 
    a [NetworkQuality](./NetworkQuality) and a [Participant](./Participant) objects that provides details on the network quality 
    specifically for a given participant.

      ```javascript 
      event = { participant: Participant, networkQuality: NetworkQuality }
      ```

  - [`ROOM_RECORDING_STARTED`](./CallsApiEvent#room-recording-started) - An event that is triggered once
    a Room recording starts. It includes [RecordingType](./RecordingType) enum value which corresponds to the type of
    recording initiated.

      ```javascript
      event = { recordingType: RecordingType }
      ```


### Returns

- `N/A`

### Example

Let's assume you have an audio HTML element with the id `remoteAudio` and video HTML elements with the ids `localVideo`
and `localScreenShare`.

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder()
        .setAutoReconnect(true) // Required in order to receive RECONNECT and RECONNECTED events
        .build());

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

roomCall.on(CallsApiEvent.TALKING_WHILE_MUTED, function (event) {
    console.log('You are talking while muted. Do you want to unmute?');
});

roomCall.on(CallsApiEvent.STARTED_TALKING, function (event) {
    console.log('You started talking!');
});

roomCall.on(CallsApiEvent.STOPPED_TALKING, function (event) {
    console.log('You stopped talking!');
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

roomCall.on(CallsApiEvent.SCREEN_SHARE_ADDED, function (event) {
  $('#localScreenShare').srcObject = event.stream;
});

roomCall.on(CallsApiEvent.SCREEN_SHARE_REMOVED, function (event) {
  $('#localScreenShare').srcObject = null;
});

roomCall.on(CallsApiEvent.RECONNECTING, function (event) {
  console.log('Room call is being reconnected, hang tight!');
})

roomCall.on(CallsApiEvent.RECONNECTED, function (event) {
  console.log(`You have successfully reconnected the call!`);
});

roomCall.on(CallsApiEvent.PARTICIPANT_DISCONNECTED, function (event) {
  console.log(`Participant ${event.participant.endpoint.identifier} has disconnected!`);
});

roomCall.on(CallsApiEvent.PARTICIPANT_RECONNECTED, function (event) {
  console.log(`Participant ${event.participant.endpoint.identifier} has reconnected!`);
});

roomCall.on(CallsApiEvent.NETWORK_QUALITY_CHANGED, (event) => {
  console.log(`Local network quality: ${NetworkQuality[event.networkQuality]}`);
});

roomCall.on(CallsApiEvent.PARTICIPANT_NETWORK_QUALITY_CHANGED, (event) => {
  console.log(`Network quality of ${event.participant.endpoint.identifier}: ${NetworkQuality[event.networkQuality]}`);
});

roomCall.on(CallsApiEvent.ROOM_RECORDING_STARTED, (event) => {
  console.log(`Room recording started with type ${event.recordingType}`);
});
```

\
\
<a id="remove-listener"></a>

## `removeListener(eventName, eventHandler)`

### Description

Removes a previously registered room call event handler. Pass the exact same handler function reference that was used with [`on(...)`](#on).

### Arguments

- `eventName`: [`CallsApiEvent`](./CallsApiEvent) -
  Name of the room call event.
- `eventHandler`: `CallsEventHandlers` - The same function reference that was previously registered with [`on(...)`](#on).

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let roomCall = infobipRTC.joinRoom('test_room');

const handleJoined = (event) => {
    console.log(`Joined room ${event.name}.`);
};

roomCall.on(CallsApiEvent.ROOM_JOINED, handleJoined);

// later
roomCall.removeListener(CallsApiEvent.ROOM_JOINED, handleJoined);