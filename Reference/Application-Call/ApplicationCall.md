- [`id(): String`](#id)
- [`options(): ApplicationCallOptions`](#options)
- [`customData(): CustomData`](#custom-data)
- [`status(): CallStatus`](#status)
- [`duration(): number`](#duration)
- [`startTime(): Date`](#start-time)
- [`establishTime(): Date`](#establish-time)
- [`endTime(): Date`](#end-time)
- [`callsConfigurationId(): String`](#calls-configuration-id)
- [`mute(shouldMute: boolean): Promise<void>`](#mute)
- [`muted(): boolean`](#muted)
- [`sendDTMF(dtmf: String): Promise<void>`](#send-dtmf)
- [`pauseIncomingVideo(): void;`](#pause-incoming-video)
- [`resumeIncomingVideo(): void;`](#resume-incoming-video)
- [`cameraVideo(cameraVideo: boolean): Promise<void>`](#camera-video)
- [`hasCameraVideo(): boolean`](#has-camera-video)
- [`stopVideo(): Promise<void>`](#stop-video)
- [`screenShare(screenShare: boolean): Promise<void>`](#screen-share)
- [`startScreenShare(displayOptions?: DisplayOptions): Promise<void>`](#start-screen-share)
- [`stopScreenShare(): Promise<void>`](#stop-screen-share)
- [`hasScreenShare(): boolean`](#has-screen-share)
- [`setAudioInputDevice(deviceId: String): Promise<void>`](#set-audio-input-device)
- [`setVideoInputDevice(deviceId: String: Promise<void>)`](#set-video-input-device)
- [`setAudioFilter(audioFilter: AudioFilter): Promise<void>`](#set-audio-filter)
- [`clearAudioFilter(): Promise<void>`](#clear-audio-filter)
- [`setVideoFilter(videoFilter: VideoFilter): Promise<void>`](#set-video-filter)
- [`clearVideoFilter(): Promise<void>`](#clear-video-filter)
- [`localCapturer(): LocalCapturer`](#local-capturer)
- [`serverCapturer(): ServerCapturer`](#server-capturer)
- [`dataChannel(): DataChannel`](#data-channel)
- [`cameraOrientation(): CameraOrientation`](#camera-orientation)
- [`setCameraOrientation(cameraOrientation: CameraOrientation): Promise<void>`](#set-camera-orientation)
- [`setAudioQualityMode(audioQualityMode: AudioQualityMode): void`](#set-audio-quality-mode)
- [`audioQualityMode(): AudioQualityMode`](#audio-quality-mode)
- [`hangup(): void`](#hangup)
- [`recordingState(): RecordingState`](#recording-state)
- [`on(applicationCallApiEvent: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#on-call)
- [`removeListener(applicationCallApiEvent: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#remove-listener-call)

\
\
<a id="id"></a>

## `id()`

### Description

Returns a unique call identifier.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Call ID.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
console.log(`Call ID: ${applicationCall.id()}`);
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

- [`ApplicationCallOptions`](./ApplicationCallOptions) - Call options the call was started with.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().build());
console.log(`Call options: ${JSON.stringify(applicationCall.options())}`);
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

- [`CustomData`](./CustomData) - Value of the `customData` field that is defined as an object of key-value `string`
  pairs.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCallOptions = ApplicationCallOptions.builder().setCustomData({'city': 'New York'}).build();
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', applicationCallOptions);
console.log(`Custom data: ${JSON.stringify(applicationCall.customData())}`);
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
console.log(`Call status: ${applicationCall.status()}`);
```

\
\
<a id="duration"></a>

## `duration()`

### Description

Returns call duration in seconds calculated from the time call was established. Initially, duration is 0.

### Arguments

- `N/A`

### Returns

- [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Call duration in
  seconds.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.HANGUP, _ => {
    let durationInSeconds = applicationCall.duration();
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
console.log(`Start time: ${applicationCall.startTime()}`);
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    console.log(`Establish time: ${applicationCall.establishTime()}`);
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');

applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.hangup();
});

applicationCall.on(CallsApiEvent.HANGUP, _ => {
    console.log(`End time: ${applicationCall.endTime()}`);
});
```

\
\
<a id="calls-configuration-id"></a>

## `callsConfigurationId()`

### Description

Returns a unique Calls Configuration identifier associated with your Calls Configuration logical entity created through
our Calls API.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Represents the
  `Calls Configuration ID` which is configured using
  the [`Calls Configuration API`](https://www.infobip.com/docs/api/channels/voice/calls/calls-configurations).

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
console.log(`Calls Configuration ID: ${applicationCall.callsConfigurationId()}`);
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.mute(true)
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.mute(true);
    let muted = applicationCall.muted() ? 'muted' : 'not muted';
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.sendDTMF('1')
        .catch(error => console.log(`Error: ${error}`));
});
```

\
\
<a id="pause-incoming-video"></a>

## `pauseIncomingVideo()`

### Description

Stop receiving the video media of other participants.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    document.addEventListener('visibilitychange', () => {
        if (document.visibilityState !== 'visible') {
            console.log('Browser lost focus, stop showing remote video media.');
            applicationCall.pauseIncomingVideo()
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

Start receiving the video media of other participants.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    document.addEventListener('visibilitychange', () => {
        if (document.visibilityState === 'visible') {
            console.log('Browser got focus back, start showing remote video media again.');
            applicationCall.resumeIncomingVideo()
                .catch(error => console.log(`Error: ${error}`));
        }
    });
});
```

\
\
<a id="camera-video"></a>

## `cameraVideo(cameraVideo)`

### Description

Controls whether the local camera video should be enabled. For video calls it is enabled by default.

### Arguments

- `cameraVideo`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  Whether local camera video should be enabled.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.cameraVideo(true)
        .catch(error => console.log(`Error: ${error}`));
});
```

\
\
<a id="has-camera-video"></a>

## `hasCameraVideo()`

### Description

Returns information whether the current call has local camera video.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - `true` if the
  call has local camera video, otherwise `false`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCallOptions = ApplicationCallOptions.builder().setVideo(true).build();
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', applicationCallOptions);
let callType = applicationCall.hasLocalVideo() ? 'video' : 'audio';
console.log(`Making ${callType} application call.`);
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().setVideo(true).build());

applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    // Stop all local video streams (camera and screen share)
    applicationCall.stopVideo()
        .catch(error => console.log(`Error: ${error}`));
});

applicationCall.on(CallsApiEvent.CAMERA_VIDEO_REMOVED, _ => {
    console.log('Local camera video stopped');
});

applicationCall.on(CallsApiEvent.SCREEN_SHARE_REMOVED, _ => {
    console.log('Local screen share stopped');
});
```

\
\
<a id="screen-share"></a>

## `screenShare(screenShare)`

> **_Please note that this method has been deprecated. Instead, you should use
the [`startScreenShare`](#start-screen-share) and [`stopScreenShare`](#stop-screen-share) methods._**

### Description

Toggles sharing the screen during the call.

After one participant in the call starts sharing their screen, the `screen-share-added` event will be triggered on their
side, and `participant-screen-share-added` event will be triggered for the other side.
After one participant in the call stops sharing their screen, the `screen-share-removed` event will be triggered on
their side, and `participant-screen-share-removed` event will be triggered for the other side.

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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.screenShare(true)
        .catch(error => console.log(`Error: ${error}`));
});
applicationCall.on(CallsApiEvent.SCREEN_SHARE_ADDED, _ => {
    console.log('Started sharing screen');
})
```

\
\
<a id="start-screen-share"></a>

## `startScreenShare(displayOptions)`

### Description

Starts sharing the screen during the call and optionally controls the type of display surfaces which can be shared.

After one participant in the call starts sharing their screen, the `screen-share-added` event will be triggered on their
side, and `participant-screen-share-added` event will be triggered for the other side.

This method is not available in mobile versions of browsers.

Note that the screenshare control through the [`DisplayOptions`](./DisplayOptions) is not supported on all web browsers.
Before attempting to use this feature, please consult
the [`browser compatibility table`](https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackSettings/displaySurface#browser_compatibility).

### Arguments

- `displayOptions`: [`DisplayOptions`](./DisplayOptions) - Optional argument which provides control over surfaces that
  can be shared during the call. If not provided, no restrictions on display surfaces that can be shared are set.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
let displayOptions: DisplayOptions = {allowedDisplayOptions: ['window', 'monitor']}
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.startScreenShare(displayOptions)
        .catch(error => console.log(`Error: ${error}`));
});
applicationCall.on(CallsApiEvent.SCREEN_SHARE_ADDED, _ => {
    console.log('Started sharing screen');
})
```

\
\
<a id="stop-screen-share"></a>

## `stopScreenShare()`

### Description

Stops sharing the screen during the call.

After one participant in the call stops sharing their screen, the `screen-share-removed` event will be triggered on
their side, and `participant-screen-share-removed` event will be triggered for the other side.

This method is not available in mobile versions of browsers.

### Arguments

- `none`

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.SCREEN_SHARE_ADDED, _ => {
    applicationCall.stopScreenShare()
        .catch(error => console.log(`Error: ${error}`));
});
applicationCall.on(CallsApiEvent.SCREEN_SHARE_REMOVED, _ => {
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
  the screen is being shared, otherwise `false`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.screenShare(true);
});
applicationCall.on(CallsApiEvent.SCREEN_SHARE_ADDED, _ => {
    if (applicationCall.hasScreenShare()) {
        console.log('Sharing screen...');
    }
})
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.setAudioInputDevice('audioDeviceId')
        .catch(error => console.log(`Error: ${error}`));
});
```

\
\
<a id="set-video-input-device"></a>

## `setVideoInputDevice(deviceId)`

### Description

Sets the video input device with the given id to be used during the call.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Video input device identifier.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().setVideo(true).build());
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.setVideoInputDevice('videoDeviceId')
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
let audioFilter = createAudioFilterImplementation();
applicationCall.setAudioFilter(audioFilter);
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
let audioFilter = createAudioFilterImplementation();
applicationCall.setAudioFilter(audioFilter);

applicationCall.clearAudioFilter();
```

\
\
<a id="set-video-filter"></a>

## `setVideoFilter(videoFilter)`

### Description

Sets the video filter to be used during the video call.
Passing `null` will remove and release any already existing video filter.

### Arguments

- `videoFilter`: [`VideoFilter`](./VideoFilter) - An object instance which implements the `VideoFilter` interface.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves once the filter has been applied to the current video stream.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().setVideo(true).build());
let videoFilter = createVideoFilterImplementation();
applicationCall.setVideoFilter(videoFilter);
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().setVideo(true).build());
let videoFilter = createVideoFilterImplementation();
applicationCall.setVideoFilter(videoFilter);

applicationCall.clearVideoFilter();
```

\
\
<a id="local-capturer"></a>

## `localCapturer()`

### Description

Gets an instance of [`LocalCapturer`](./LocalCapturer), which can be used to take screenshots of participants' videos
and download them directly to the machine.

### Arguments

- `none`

### Returns

- [`LocalCapturer`](./LocalCapturer) - Returns an instance of a capturer used for storing screenshots locally.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().setVideo(true).build());
let identity = "capture_test_identity";
let videoType = VideoType.CAMERA;

// we take a screenshot of the participant's camera, and download it to the local machine as a `.png` file
applicationCall.localCapturer().takeScreenshot(identity, videoType)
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

Gets an instance of [`ServerCapturer`](./ServerCapturer), which is used to upload screenshots of participants' videos to
the cloud. These screenshots can subsequently be retrieved using
the [WebRTC Files API](https://www.infobip.com/docs/api/channels/webrtc-calls/webrtc).

### Arguments

- `none`

### Returns

- [`ServerCapturer`](./ServerCapturer) - Returns an instance of a capturer used for uploading screenshots to the cloud.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().setVideo(true).build());
let identity = "capture_test_identity";
let videoType = VideoType.SCREENSHARE;

// we take a screenshot of the participant's screen share, which is directly uploaded to the server (cloud)
applicationCall.serverCapturer().takeScreenshot(identity, videoType)
    .then(fileResponse => {
        console.log(`Screenshot uploaded to the server with id: ${fileResponse.id}, and name: ${fileResponse.name}`);
    }).catch(err => {
    console.log('There was an error uploading a screenshot to the server!');
});
```

\
\
<a id="data-channel"></a>

## `dataChannel()`

### Description

Gets an instance of [`DataChannel`](./DataChannel), that should be used to send and receive data during the current
call.

### Arguments

- `none`

### Returns

- [`DataChannel`](./DataChannel) - Returns an instance of a data channel.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().setDataChannel(true).build());

applicationCall.dataChannel().send("Hello world!")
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
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build();
let applicationCallOptions = ApplicationCallOptions.builder().setVideo(true).setVideoOptions(videoOptions).build();
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', applicationCallOptions);
console.log(`Camera orientation is: ${applicationCall.cameraOrientation()}`);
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
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().setVideo(true).build());
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.setCameraOrientation(CameraOrientation.BACK)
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
  applicationCall.setAudioQualityMode(AudioQualityMode.LOW_DATA)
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
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
console.log(`Audio quality mode: ${applicationCall.audioQualityMode()}`);
```

\
\
<a id="hangup"></a>

## `hangup()`

### Description

Hangs up a call, which ends up in the party receiving
a [`CallsApiEvent.HANGUP`](./CallsApiEvent#hangup) event, after the hangup is processed by
Infobip's platform.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
applicationCall.on(CallsApiEvent.ESTABLISHED, _ => {
    applicationCall.hangup();
});
```

\
\
<a id="recording-state"></a>

## `recordingState()`

### Description

Getter for the `recordingState` field.

### Arguments

- `none`

### Returns

- [`RecordingState`](./RecoridngState) - Value of the `recordingState` field that represents the recording state of the
  current call/dialog/conference and is updated each time the recording starts/stops.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');
console.log(`Recording state: ${applicationCall.recordingState()}`);
```

\
\
<a id="on-call"></a>

## `on(eventName, eventHandler)`

### Description

Configures the event handler for application call events.

### Arguments

- `eventName`: [`CallsApiEvent`](./CallsApiEvent) - Name of the application call event. Allowed values are shown
  in [`CallsApiEvent`](./CallsApiEvent).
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

    - [`HANGUP`](./CallsApiEvent#hangup) - A received [`ErrorCode`](./ErrorCode) object provides details about the
      reason for the call hang-up, along with a [`TotalMediaStats`](./TotalMediaStats) object that offers a
      comprehensive summary of the call's audio statistics.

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

    - [`CAMERA_VIDEO_REMOVED`](./CallsApiEvent#camera-video-removed) - A [`VideoRemovalReason`](./VideoRemovalReason)
      enum value giving additional info on the reason for removing the camera video.

        ```javascript
        event = { reason: VideoRemovalReason }
        ```

    - [`SCREEN_SHARE_ADDED`](./CallsApiEvent#screen-share-added) -
      A [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object representing the media in
      the call is received in the event object.

        ```javascript
        event = { stream: MediaStream }
        ```

    - [`SCREEN_SHARE_REMOVED`](./CallsApiEvent#screen-share-removed) - A [`VideoRemovalReason`](./VideoRemovalReason)
      enum value giving additional info on the reason for removing the screen share.

        ```javascript
        event = { reason: VideoRemovalReason }
        ```

    - [`CONFERENCE_JOINED`](./CallsApiEvent#conference-joined) - Data containing conference information is
      received in the event object. It contains conference id, name and array of [`Participant`](./Participant) objects
      representing the participants that are already in the conference.

        ```javascript
        event = { id: string, name: string, participants: Participant[] }
        ```

    - [`CONFERENCE_LEFT`](./CallsApiEvent#conference-left) - A received [`ErrorCode`](./ErrorCode) object provides
      details about the reason for the participant leaving the conference.

        ```javascript
        event = { errorCode: ErrorCode }
        ```

    - [`PARTICIPANT_JOINING`](./CallsApiEvent#participant-joining) - A [`Participant`](./Participant) object
      representing the participant joining the conference.

        ```javascript
        event = { participant: Participant }
        ```

    - [`PARTICIPANT_JOINED`](./CallsApiEvent#participant-joined) - A [`Participant`](./Participant) object representing
      the participant that joined the conference.

        ```javascript
        event = { participant: Participant }
        ```

    - [`PARTICIPANT_MUTED`](./CallsApiEvent#participant-muted) - A [`Participant`](./Participant) object representing
      the participant that was muted.

        ```javascript
        event = { participant: Participant }
        ```

    - [`PARTICIPANT_UNMUTED`](./CallsApiEvent#participant-unmuted) - A [`Participant`](./Participant) object
      representing the participant that was unmuted.

        ```javascript
        event = { participant: Participant }
        ```

    - [`PARTICIPANT_DEAF`](./CallsApiEvent#participant-deaf) - A [`Participant`](./Participant) object representing the
      participant that was deafened.

        ```javascript
        event = { participant: Participant }
        ```

    - [`PARTICIPANT_UNDEAF`](./CallsApiEvent#participant-undeaf) - A [`Participant`](./Participant) object representing
      the participant that was undeafened.

        ```javascript
        event = { participant: Participant }
        ```

    - [`PARTICIPANT_BLINDED`](./CallsApiEvent#participant-blinded) - A [`Participant`](./Participant) object representing the
      participant that was blinded.

        ```javascript
        event = { participant: Participant }
        ```

    - [`PARTICIPANT_UNBLINDED`](./CallsApiEvent#participant-unblinded) - A [`Participant`](./Participant) object representing
      the participant that was unblinded.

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

    - [`PARTICIPANT_STARTED_TALKING`](./CallsApiEvent#participant-started-talking) - A [`Participant`](./Participant)
      object representing the participant that started talking.

        ```javascript
        event = { participant: Participant }
        ```

    - [`PARTICIPANT_STOPPED_TALKING`](./CallsApiEvent#participant-stopped-talking) - A [`Participant`](./Participant)
      object representing the participant that stopped talking.

        ```javascript
        event = { participant: Participant }
        ```

    - [`PARTICIPANT_LEFT`](./CallsApiEvent#participant-left) - A [`Participant`](./Participant) object representing the
      participant that left the conference.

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

    - [`DIALOG_JOINED`](./CallsApiEvent#dialog-joined) - Dialog information is received in the event object. It contains
      dialog id and a [`Participant`](./Participant) object representing the remote participant of the dialog.

        ```javascript
        event = { id: string, remote: Participant }
        ```

    - [`DIALOG_LEFT`](./CallsApiEvent#dialog-left) - A received [`ErrorCode`](./ErrorCode) object provides details about
      the reason for the participant leaving the dialog.

        ```javascript
        event = { errorCode: ErrorCode }
        ```

    - [`RECONNECTING`](./CallsApiEvent#reconnecting) - No additional data is provided in the event object.

        ```javascript
        event = {}
        ```

    - [`RECONNECTED`](./CallsApiEvent#reconnected) - 
      A [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object representing the media in
      the call is received in the event object.

        ```javascript
        event = { stream: MediaStream }
        ```

    - [`NETWORK_QUALITY_CHANGED`](./CallsApiEvent#network-quality-changed) - An event containing
      a [NetworkQuality](./NetworkQuality) and a [CurrentMediaStats](./CurrentMediaStats) objects provides details on
      the network quality of a local participant and its corresponding media stats.

        ```javascript
        event = { networkQuality: NetworkQuality, currentMediaStats: CurrentMediaStats }
        ```

    - [`PARTICIPANT_NETWORK_QUALITY_CHANGED`](./CallsApiEvent#participant-network-quality-changed) - An event containing
      a [NetworkQuality](./NetworkQuality) and a [Participant](./Participant) objects provides details on the network
      quality specifically for a given participant.

        ```javascript 
        event = { participant: Participant, networkQuality: NetworkQuality }
        ```

    - [`CALL_RECORDING_STARTED`](./CallsApiEvent#call-recording-started) - An event that is triggered once a call
      recording starts. It includes [RecordingType](./RecordingType) enum value which corresponds to the type of 
      recording initiated.

        ```javascript
        event = { recordingType: RecordingType }
        ```

    - [`CALL_RECORDING_STOPPED`](./CallsApiEvent#call-recording-stopped) - An event that is triggered once a call
      recording stops.

        ```javascript
        event = {}
        ```

    - [`CONFERENCE_RECORDING_STARTED`](./CallsApiEvent#conference-recording-started) - An event that is triggered once a
      conference recording starts. It includes [RecordingType](./RecordingType) enum value which corresponds to the 
      type of recording initiated.

        ```javascript
        event = { recordingType: RecordingType }
        ```

    - [`CONFERENCE_RECORDING_STOPPED`](./CallsApiEvent#conference-recording-stopped) - An event that is triggered once a
      conference recording stops.

        ```javascript
        event = {}
        ```

    - [`DIALOG_RECORDING_STARTED`](./CallsApiEvent#dialog-recording-started) - An event that is triggered once a dialog
      recording starts. It includes [RecordingType](./RecordingType) enum value which corresponds to the type of 
      recording initiated.

        ```javascript
        event = { recordingType: RecordingType }
        ```

    - [`DIALOG_RECORDING_STOPPED`](./CallsApiEvent#dialog-recording-stopped) - An event that is triggered once a dialog
      recording stops.

        ```javascript
        event = {}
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

    - [`ROLE_CHANGED`](./CallsApiEvent#role-changed) -
      A [`Role`](./Role) object representing the new role of the local participant.

        ```javascript
        event = { role: Role }
        ```

    - [`PARTICIPANT_ROLE_CHANGED`](./CallsApiEvent#participant-role-changed) -
      A [`Participant`](./Participant) object representing the participant whose role has changed.

        ```javascript
        event = { participant: Participant }
        ```
      
    - [`MESSAGE_RECEIVED`](./CallsApiEvent#message-received) - A message sent to a WebRTC endpoint using the Calls API.

        ```javascript
        event = { message: string }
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

### Arguments 

### Returns

- `N/A`

### Example

Let's assume you have an audio HTML element with the id `callAudio` and video HTML elements with the ids `localVideo`
and `remoteVideo`.

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder()
        .setAutoReconnect(true) // Required in order to receive RECONNECTING and RECONNECTED events
        .build());

applicationCall.on(CallsApiEvent.RINGING, () => {
    console.log('Ringing...');
});

applicationCall.on(CallsApiEvent.EARLY_MEDIA, (event) => {
    console.log('Ringtone playing...');
    $('#callAudio').srcObject = event.stream;
});

applicationCall.on(CallsApiEvent.ESTABLISHED, (event) => {
    $('#callAudio').srcObject = event.stream;
});

applicationCall.on(CallsApiEvent.CAMERA_VIDEO_ADDED, (event) => {
    $('#localVideo').srcObject = event.stream;
});

applicationCall.on(CallsApiEvent.PARTICIPANT_CAMERA_VIDEO_ADDED, (event) => {
    console.log(`Participant: ${event.participant.endpoint.identifier} turned on their camera`);
    $('#remoteVideo').srcObject = event.stream;
});

applicationCall.on(CallsApiEvent.PARTICIPANT_MUTED, (event) => {
    console.log(`Participant: ${event.participant.endpoint.identifier} is muted`);
});

applicationCall.on(CallsApiEvent.PARTICIPANT_UNMUTED, (event) => _ => {
    console.log(`Participant: ${event.participant.endpoint.identifier} is unmuted`);
});

applicationCall.on(CallsApiEvent.TALKING_WHILE_MUTED, (event) => {
    console.log('You are talking while muted. Do you want to unmute?');
});

applicationCall.on(CallsApiEvent.STARTED_TALKING, (event) => {
    console.log('You started talking!');
});

applicationCall.on(CallsApiEvent.STOPPED_TALKING, (event) => {
    console.log('You stopped talking!');
});

applicationCall.on(CallsApiEvent.HANGUP, (event) => {
    console.log(`Call finished. Status: ${event.errorCode.name}`);
});

applicationCall.on(CallsApiEvent.ERROR, (event) => {
    console.log(`An error has occurred. Error: ${event.errorCode.name}`);
});

applicationCall.on(CallsApiEvent.RECONNECTING, function (event) {
    console.log('Call is being reconnected, hang tight!');
})

applicationCall.on(CallsApiEvent.RECONNECTED, function (event) {
    console.log(`You have successfully reconnected the call!`);
});

roomCall.on(CallsApiEvent.PARTICIPANT_DISCONNECTED, function (event) {
  console.log(`Participant ${event.participant.endpoint.identifier} has disconnected!`);
});

roomCall.on(CallsApiEvent.PARTICIPANT_RECONNECTED, function (event) {
  console.log(`Participant ${event.participant.endpoint.identifier} has reconnected!`);
});

applicationCall.on(CallsApiEvent.NETWORK_QUALITY_CHANGED, (event) => {
    console.log(`Local network quality is: ${NetworkQuality[event.networkQuality]}`);
});

applicationCall.on(CallsApiEvent.PARTICIPANT_NETWORK_QUALITY_CHANGED, (event) => {
    console.log(`Network quality of ${event.participant.endpoint.identifier} is: ${NetworkQuality[event.networkQuality]}`);
});

applicationCall.on(CallsApiEvent.CALL_RECORDING_STARTED, (event) => {
    console.log(`Call recording started with type ${event.recordingType}`);
});

applicationCall.on(CallsApiEvent.CALL_RECORDING_STOPPED, (event) => {
    console.log(`Call recording stopped`);
});

applicationCall.on(CallsApiEvent.CONFERENCE_RECORDING_STARTED, (event) => {
    console.log(`Conference recording started with type ${event.recordingType}`);
});

applicationCall.on(CallsApiEvent.CONFERENCE_RECORDING_STOPPED, (event) => {
    console.log(`Conference recording stopped`);
});

applicationCall.on(CallsApiEvent.DIALOG_RECORDING_STARTED, (event) => {
    console.log(`Dialog recording started with type ${event.recordingType}`);
});

applicationCall.on(CallsApiEvent.DIALOG_RECORDING_STOPPED, (event) => {
    console.log(`Dialog recording stopped`);
});

applicationCall.on(CallsApiEvent.DISCONNECTED, (event) => {
  console.log('Call disconnected!');
});

applicationCall.on(CallsApiEvent.RECONNECTED, (event) => {
  console.log('Call reconnected!');
});

applicationCall.on(CallsApiEvent.ROLE_CHANGED, (event) => {
  console.log(`Local participant's role has changed to ${event.role.type}!`);
});

applicationCall.on(CallsApiEvent.PARTICIPANT_ROLE_CHANGED, (event) => {
  console.log(`Role of participant: ${event.participant.endpoint.identifier} has changed to ${event.participant.role?.type}!`);
});

applicationCall.on(CallsApiEvent.MESSAGE_RECEIVED, (event) => {
  console.log(`Message received: ${event.message}`);
});
```

\
\
<a id="remove-listener-call"></a>

## `removeListener(eventName, eventHandler)`

### Description

Removes a previously registered application call event handler. Pass the exact same handler function reference that was used with [`on(...)`](#on-call).

### Arguments

- `eventName`: [`CallsApiEvent`](./CallsApiEvent) -
  Name of the application call event.
- `eventHandler`: `CallsEventHandlers` - The same function reference that was previously registered with [`on(...)`](#on-call).

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628');

const handleEstablished = (event) => {
    console.log('Application call established.');
};

applicationCall.on(CallsApiEvent.ESTABLISHED, handleEstablished);

// later
applicationCall.removeListener(CallsApiEvent.ESTABLISHED, handleEstablished);