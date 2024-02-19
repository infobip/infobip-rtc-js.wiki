- [`getAudioInputDevices(): Promise<MediaDevice[]>`](#get-audio-input-devices)
- [`getAudioOutputDevices(): Promise<MediaDevice[]>`](#get-audio-output-devices)
- [`getVideoInputDevices(): Promise<MediaDevice[]>`](#get-video-input-devices)
- [`getMediaStream(deviceId: string): Promise<MediaStream>`](#get-media-stream)
- [`getAudioMediaStream(deviceId: string | null): Promise<MediaStream>`](#get-audio-media-stream)
- [`getVideoMediaStream(deviceId: string | null, cameraOrientation?: CameraOrientation): Promise<MediaStream>`](#get-video-media-stream)
- [`closeMediaStream(mediaStream: MediaStream)`](#close-media-stream)

\
\
<a name="get-audio-input-devices"></a>

## `getAudioInputDevices()`

### Description

Returns an array of [`MediaDevice`](./MediaDevice) objects representing the available audio input devices.

### Arguments

- `none`

### Returns

- [`Promise<MediaDevice[]>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - 
  Promise that resolves to an array of [`MediaDevice`](./MediaDevice) objects.

### Example

```javascript
RTCMediaDevice.getAudioInputDevices().then(
    mediaDevices => {
        console.log(`Available audio input devices: ${mediaDevices.map(device => device.label).join(', ')}`)
    }
);
```

\
\
<a name="get-audio-output-devices"></a>

## `getAudioOutputDevices()`

### Description

Returns an array of [`MediaDevice`](./MediaDevice) objects representing the available audio output devices.

### Arguments

- `none`

### Returns

- [`Promise<MediaDevice[]>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) -
  Promise that resolves to an array of [`MediaDevice`](./MediaDevice) objects.

### Example

```javascript
RTCMediaDevice.getAudioOutputDevices().then(
    mediaDevices => {
        console.log(`Available audio ouput devices: ${mediaDevices.map(device => device.label).join(', ')}`)
    }
);
```

\
\
<a name="get-video-input-devices"></a>

## `getVideoInputDevices()`

### Description

Returns an array of [`MediaDevice`](./MediaDevice) objects representing the available video input devices.

### Arguments

- `none`

### Returns

- [`Promise<MediaDevice[]>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) -
  Promise that resolves to an array of [`MediaDevice`](./MediaDevice) objects.

### Example

```javascript
RTCMediaDevice.getVideoInputDevices().then(
    mediaDevices => {
        console.log(`Available video input devices: ${mediaDevices.map(device => device.label).join(', ')}`)
    }
);
```

\
\
<a name="get-media-stream"></a>

## `getMediaStream(deviceId)`

### Description

Returns a [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object that represents a stream 
of media content from a device associated with a given `deviceId`.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Audio or video input device identifier.

### Returns

- [`Promise<MediaStream>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) -
  Promise that resolves to a [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object.

### Example

```javascript
RTCMediaDevice.getAudioInputDevices().then(mediaDevices => {
    let deviceId = mediaDevices[0].deviceId;
    RTCMediaDevice.getMediaStream(deviceId)
        .then(stream => $('#my-audio').srcObject = stream);
});
```

\
\
<a name="get-audio-media-stream"></a>

## `getAudioMediaStream(deviceId)`

### Description

Returns a [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object that represents a stream
of an audio media content from a device associated with a given `deviceId`.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Audio input device identifier.

### Returns

- [`Promise<MediaStream>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) -
  Promise that resolves to a [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object.

### Example

```javascript
RTCMediaDevice.getAudioMediaStream(null)
    .then(stream => $('#my-audio').srcObject = stream);
```

\
\
<a name="get-video-media-stream"></a>

## `getVideoMediaStream(deviceId, cameraOrientation)`

### Description

Returns a [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object that represents a stream
of a video media content from a device associated with a given `deviceId`.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Video input device identifier.
- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Optional enum value representing camera facing mode
  of the preview video. Default value is [`FRONT`](./CameraOrientation#front).

### Returns

- [`Promise<MediaStream>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) -
  Promise that resolves to a [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) object.

### Example

```javascript
RTCMediaDevice.getVideoMediaStream(null)
    .then(stream => $('#my-video').srcObject = stream);
```

\
\
<a name="close-media-stream"></a>

## `closeMediaStream(mediaStream)`

### Description

Closes a media stream. This should be done whenever the stream is not needed anymore or an interaction with it is over.

### Arguments

- `mediaStream`: [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) -
  A media stream that you want to close.

### Returns

- `N/A`

### Example

```javascript
const stream = $('#my-video').srcObject;

RTCMediaDevice.closeMediaStream(stream);
$('#my-video').srcObject = null;
```