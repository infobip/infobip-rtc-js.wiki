# `extends` [`Call`](./Call)

- [`options(): WebrtcCallOptions`](#options)
- [`pauseIncomingVideo(): void`](#pause-incoming-video)
- [`resumeIncomingVideo(): void`](#resume-incoming-video)
- [`cameraVideo(cameraVideo: boolean): Promise<void>`](#camera-video)
- [`hasCameraVideo(): boolean`](#has-camera-video)
- [`hasRemoteCameraVideo(): boolean`](#has-remote-camera-video)
- [`stopVideo(): Promise<void>`](#stop-video)
- [`screenShare(screenShare: boolean): Promise<void>`](#screen-share)
- [`startScreenShare(displayOptions?: DisplayOptions): Promise<void>`](#start-screen-share)
- [`stopScreenShare(): Promise<void>`](#stop-screen-share)
- [`hasScreenShare(): boolean`](#has-screen-share)
- [`hasRemoteScreenShare(): boolean`](#has-remote-screen-share)
- [`setVideoInputDevice(deviceId: string): Promise<void>`](#set-video-input-device)
- [`cameraOrientation(): CameraOrientation`](#camera-orientation)
- [`setCameraOrientation(cameraOrientation: CameraOrientation): Promise<void>`](#set-camera-orientation)
- [`setVideoFilter(videoFilter: VideoFilter): Promise<void>`](#set-video-filter)
- [`videoFilter(): VideoFilter`](#video-filter)
- [`clearVideoFilter(): Promise<void>`](#clear-video-filter)
- [`localCapturer(): LocalWebrtcCapturer`](#local-capturer)
- [`serverCapturer(): ServerWebrtcCapturer`](#server-capturer)
- [`dataChannel(): DataChannel`](#data-channel)
- [`on(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#on-call)
- [`removeListener(event: CallsApiEvent, eventHandler: CallsEventHandlers): void`](#remove-listener-call)

\
\
<a id="options"></a>

## `options()`

### Description

Returns the call options this call was started with.

### Arguments

- `none`

### Returns

- [`WebrtcCallOptions`](./WebrtcCallOptions) - Call options the call was started with.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder().build());
console.log(`Call options: ${JSON.stringify(webrtcCall.options())}`);
```

\
\
<a id="pause-incoming-video"></a>

## `pauseIncomingVideo()`

### Description

Stop receiving the video media of the remote participant.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    document.addEventListener('visibilitychange', () => {
        if (document.visibilityState !== 'visible') {
            console.log('Browser lost focus, stop showing remote video media.');
            webrtcCall.pauseIncomingVideo()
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

Start receiving the video media of the remote participant.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    document.addEventListener('visibilitychange', () => {
        if (document.visibilityState === 'visible') {
            console.log('Browser got focus back, start showing remote video media again.');
            webrtcCall.resumeIncomingVideo()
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
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    webrtcCall.cameraVideo(true)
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
let webrtcCallOptions = WebrtcCallOptions.builder().setVideo(true).build();
let webrtcCall = infobipRTC.callWebrtc('alice', webrtcCallOptions);
let callType = webrtcCall.hasCameraVideo() ? 'video' : 'audio';
console.log(`Making ${callType} WebRTC call.`);
```

\
\
<a id="has-remote-camera-video"></a>

## `hasRemoteCameraVideo()`

### Description

Returns information whether the current call has remote video.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - `true` if the
  call has remote video, otherwise `false`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    let remoteVideo = webrtcCall.hasRemoteCameraVideo() ? 'has camera video' : 'doesn\'t have camera video';
    console.log(`Remote user ${remoteVideo}.`);
});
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
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder().setVideo(true).build());

webrtcCall.on(CallsApiEvent.ESTABLISHED, _ => {
    // Stop all local video streams (camera and screen share)
    webrtcCall.stopVideo()
        .catch(error => console.log(`Error: ${error}`));
});

webrtcCall.on(CallsApiEvent.CAMERA_VIDEO_REMOVED, _ => {
    console.log('Local camera video stopped');
});

webrtcCall.on(CallsApiEvent.SCREEN_SHARE_REMOVED, _ => {
    console.log('Local screen share stopped');
});
```

\
\
<a id="screen-share"></a>

## `screenShare(screenShare)`

> **_Please note that this method is being deprecated. Instead, You can use the [`startScreenShare`](#start-screen-share) and [`stopScreenShare`](#stop-screen-share) methods._**

### Description

Toggles sharing the screen during the call.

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
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on('established', _ => {
    webrtcCall.screenShare(true)
        .catch(error => console.log(`Error: ${error}`));
});
webrtcCall.on('screen-share-added', _ => {
    console.log('Started sharing screen');
})
```

\
\
<a id="start-screen-share"></a>

## `startScreenShare(displayOptions)`

### Description

Starts sharing the screen during the call and optionally provides the ability to control surfaces which can be shared.

After one participant in the call starts sharing their screen, the `screen-share-added` event will be triggered on their side, and `remote-screen-share-added` event will be triggered on the remote side.

This method is not available in mobile versions of browsers.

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
let webrtcCall = infobipRTC.callWebrtc('alice');
let displayOptions: DisplayOptions = {allowedDisplayOptions: ['window', 'monitor']}
webrtcCall.on('established', _ => {
    webrtcCall.startScreenShare(displayOptions)
        .catch(error => console.log(`Error: ${error}`));
});
webrtcCall.on('screen-share-added', _ => {
    console.log('Started sharing screen');
})
```

\
\
<a id="stop-screen-share"></a>

## `stopScreenShare()`

### Description

Stops sharing the screen during the call.

After one participant in the call stops sharing their screen, the `screen-share-removed` event will be triggered on their side, and `remote-screen-share-removed` event will be triggered on the remote side.

This method is not available in mobile versions of browsers.

Additionally, screenshare control is not available on all web browsers. Before attempting to use this feature, please consult the [`browser compatibility table`](https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackSettings/displaySurface#browser_compatibility).

### Arguments

- `none`

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves to `void`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on('screen-share-added', _ => {
    webrtcCall.stopScreenShare()
        .catch(error => console.log(`Error: ${error}`));
});
webrtcCall.on('screen-share-removed', _ => {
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
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on('established', _ => {
    webrtcCall.screenShare(true)
        .catch(error => console.log(`Error: ${error}`));
});
webrtcCall.on('screen-share-added', _ => {
    if (webrtcCall.hasScreenShare()) {
        console.log('Sharing screen...');
    }
})
```

\
\
<a id="has-remote-screen-share"></a>

## `hasRemoteScreenShare()`

### Description

Returns information whether the remote user is sharing their screen.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - `true` if
  screen is being shared, otherwise `false`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice');
webrtcCall.on('remote-screen-share-added', _ => {
    if (webrtcCall.hasRemoteScreenShare()) {
        console.log('Remote user sharing screen...');
    }
})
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
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.Builder.setVideo(true).build());
webrtcCall.on('established', _ => {
    webrtcCall.setVideoInputDevice('videoDeviceId')
        .catch(error => console.log(`Error: ${error}`));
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
let webrtcCallOptions = WebrtcCallOptions.builder().setVideo(true).setVideoOptions(videoOptions).build();
let webrtcCall = infobipRTC.callWebrtc('alice', webrtcCallOptions);
console.log(`Camera orientation is: ${webrtcCall.cameraOrientation()}`);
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
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder().setVideo(true).build());
webrtcCall.on('established', _ => {
    webrtcCall.setCameraOrientation(CameraOrientation.BACK)
        .catch(error => console.log(`Error: ${error}`));
});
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
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder().setVideo(true).build());
let videoFilter = createVideoFilterImplementation();
webrtcCall.setVideoFilter(videoFilter);
```

\
\
<a id="video-filter"></a>

## `videoFilter()`

### Description

Gets the video filter that has been set for the video call.

### Arguments

- `none`

### Returns

- [`VideoFilter`](./VideoFilter) - An object instance which implements the `VideoFilter` interface.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder().setVideo(true).build());
let videoFilter = createVideoFilterImplementation();
webrtcCall.setVideoFilter(videoFilter);
let currentVideoFilter = webrtcCall.videoFilter();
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
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder().setVideo(true).build());
let videoFilter = createVideoFilterImplementation();
webrtcCall.setVideoFilter(videoFilter);

webrtcCall.clearVideoFilter();
```

\
\
<a id="local-capturer"></a>

## `localCapturer()`

### Description

Gets an instance of [`LocalWebrtcCapturer`](./LocalWebrtcCapturer), which can be used to take screenshots of current user's or remote's videos.

### Arguments

- `none`

### Returns

- [`LocalWebrtcCapturer`](./LocalWebrtcCapturer) - Returns an instance of a capturer used for storing screenshots locally.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder().setVideo(true).build());
let videoType = VideoType.CAMERA;

// we take a screenshot of the current user's camera, and download it to the local machine as a `.png` file
webrtcCall.localCapturer().takeLocalScreenshot(videoType)
    .then(url => {
        const link = document.createElement('a');
        link.download = `local_${videoType.toString().toLowerCase()}.png`;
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

Gets an instance of [`ServerCapturer`](./ServerCapturer), which is used to upload screenshots of current user's or remote's videos to the cloud.
These screenshots can subsequently be retrieved using the [WebRTC Files API](https://www.infobip.com/docs/api/channels/webrtc-calls/webrtc).

### Arguments

- `none`

### Returns

- [`ServerCapturer`](./ServerCapturer) - Returns an instance of a capturer used to upload screenshots to the cloud.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder().setVideo(true).build());
let videoType = VideoType.SCREENSHARE;

// take a screenshot of the remote user's screen share, which is directly uploaded to the server (cloud)
webrtcCall.serverlCapturer().takeRemoteScreenshot(videoType)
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
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder().setDataChannel(true).build());

webrtcCall.dataChannel().send('Hello world!', webrtcCall.counterpart())
    .then(id => {
        console.log(`Sent text with id: ${id} to ${webrtcCall.counterpart().identifier}`)
    });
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

  - [`REMOTE_MUTED`](./CallsApiEvent#remote-muted) - No additional data is provided in the event object.

      ```javascript
      event = {}
      ```

  - [`REMOTE_UNMUTED`](./CallsApiEvent#remote-unmuted) - No additional data is provided in the event object.

      ```javascript
      event = {}
      ```

  - [`TALKING_WHILE_MUTED`](./CallsApiEvent#talking-while-muted) - No additional data is provided in the
    event object.

      ```javascript
      event = {}
      ```

  - [`REMOTE_DISCONNECTED`](./CallsApiEvent#remote-disconnected) - No additional data is provided in the event object.

      ```javascript
      event = {}
      ```

  - [`REMOTE_RECONNECTED`](./CallsApiEvent#remote-reconnected) - No additional data is provided in the event object.

      ```javascript
      event = {}
      ```

  - [`REMOTE_CAMERA_VIDEO_ADDED`](./CallsApiEvent#remote-camera-video-added) -
      A [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream)
      object representing the remote user's camera video stream.

      ```javascript
      event = { stream: MediaStream }
      ```

  - [`REMOTE_CAMERA_VIDEO_REMOVED`](./CallsApiEvent#remote-camera-video-removed) - No additional data is provided in the event object.

      ```javascript
      event = {}
      ```

  - [`REMOTE_SCREEN_SHARE_ADDED`](./CallsApiEvent#remote-screen-share-added) -
      A [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream)
      object representing the remote user's screen share stream.

      ```javascript
      event = { stream: MediaStream }
      ```

  - [`REMOTE_SCREEN_SHARE_REMOVED`](./CallsApiEvent#remote-screen-share-removed) - No additional data is provided in the event object.

      ```javascript
      event = {}
      ```

  - [`NETWORK_QUALITY_CHANGED`](./CallsApiEvent#network-quality-changed) - An event containing a
    [NetworkQuality](./NetworkQuality) and a [CurrentMediaStats](./CurrentMediaStats) objects that provides details on the
    network quality of a local participant and its corresponding media stats.

      ```javascript
      event = { networkQuality: NetworkQuality, currentMediaStats: CurrentMediaStats }
      ```

  - [`REMOTE_NETWORK_QUALITY_CHANGED`](./CallsApiEvent#remote-network-quality-changed) - An event containing a 
    [NetworkQuality](./NetworkQuality) object that provides details on the network quality of a remote participant

      ```javascript
      event = { networkQuality: NetworkQuality }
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

### Returns

- `N/A`

### Example

Let's assume you have an audio HTML element with the id `callAudio` and video HTML elements with the ids `cameraVideo`, `remoteCameraVideo`,
`screenShareVideo`, and `remoteScreenShareVideo`.

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
let webrtcCall = infobipRTC.callWebrtc('alice', WebrtcCallOptions.builder()
        .setAutoReconnect(true) // Required in order to receive RECONNECTING and RECONNECTED events
        .build());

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

webrtcCall.on(CallsApiEvent.REMOTE_DISCONNECTED, (event) => {
  console.log('Remote user has been disconnected!');
});

webrtcCall.on(CallsApiEvent.REMOTE_RECONNECTED, (event) => {
  console.log('Remote user has been reconnected!');
});

webrtcCall.on(CallsApiEvent.DISCONNECTED, (event) => {
  console.log('Call disconnected!');
});

webrtcCall.on(CallsApiEvent.RECONNECTED, (event) => {
  console.log('Call reconnected!');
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

webrtcCall.on(CallsApiEvent.REMOTE_UNMUTED, (event) => {
    console.log(`Remote user is unmuted`);
});

webrtcCall.on(CallsApiEvent.TALKING_WHILE_MUTED, (event) => {
    console.log(`You are talking while muted. Do you want to unmute?`);
});

webrtcCall.on(CallsApiEvent.NETWORK_QUALITY_CHANGED, (event) => {
    console.log(`Local network quality is: ${NetworkQuality[event.networkQuality]}`);
});

webrtcCall.on(CallsApiEvent.REMOTE_NETWORK_QUALITY_CHANGED, (event) => {
    console.log(`Remote network quality is: ${NetworkQuality[event.networkQuality]}`);
});

webrtcCall.on(CallsApiEvent.CALL_RECORDING_STARTED, (event) => {
  console.log(`Call recording started with type ${event.recordingType}`);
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

const handleEstablished = (event) => {
    console.log('WebRTC call established.');
};

webrtcCall.on(CallsApiEvent.ESTABLISHED, handleEstablished);

// later
webrtcCall.removeListener(CallsApiEvent.ESTABLISHED, handleEstablished);
