- [`setCameraOrientation(_cameraOrientation: CameraOrientation): VideoOptionsBuilder`](#set-camera-orientation)
- [`setVideoFilter(videoFilter: VideoFilter): VideoOptionsBuilder`](#set-video-filter)
- [`setVideoMode(videoMode: VideoMode): VideoOptionsBuilder`](#set-video-mode)
- [`setCameraVideoFrameRate(cameraVideoFrameRate: number): VideoOptionsBuilder`](#set-camera-video-frame-rate)
- [`setScreenShareFrameRate(screenShareFrameRate: number): VideoOptionsBuilder`](#set-screen-share-frame-rate)
- [`setDeviceId(deviceId: string): VideoOptionsBuilder`](#set-device-id)
- [`build(): VideoOptions`](#build)

\
\
<a name="set-camera-orientation"></a>

## `setCameraOrientation(cameraOrientation)`

### Description

Setter for the `cameraOrientation` field.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Optional enum value representing camera facing mode
  for local video. Default value is [`FRONT`](./CameraOrientation#front).

### Returns

- [`VideoOptionsBuilder`](./VideoOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptionsBuilder = VideoOptions.builder();
videoOptionsBuilder.setCameraOrientation(CameraOrientation.BACK);
```

\
\
<a name="set-video-filter"></a>

## `setVideoFilter(videoFilter)`

### Description

Setter for the `videoFilter` field.

### Arguments

- `videoFilter`: [`VideoFilter`](./VideoFilter) - The object that represents the video filter to be applied on the camera video stream. Default value is null.

### Returns

- [`VideoOptionsBuilder`](./VideoOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoFilter = createVideoFilterImplementation()
let videoOptionsBuilder = VideoOptions.builder();
videoOptionsBuilder.setVideoFilter(videoFilter);
```

\
\
<a name="set-video-mode"></a>

## `setVideoMode(videoMode)`

### Description

Setter for the `videoMode` field.

### Arguments

- `videoMode`: [`videoMode`](./videoMode) - Optional enum value representing configuration used for video subscriptions
  in the call. Default value is [`PRESENTATION`](./VideoMode#presentation).

### Returns

- [`VideoOptionsBuilder`](./VideoOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptionsBuilder = VideoOptions.builder();
videoOptionsBuilder.setVideoMode(VideoMode.GRID);
```

\
\
<a name="set-camera-video-frame-rate"></a>

## `setCameraVideoFrameRate(cameraVideoFrameRate)`

### Description

Setter for the `cameraVideoFrameRate` field.

### Arguments

- `cameraVideoFrameRate`: [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Frame rate of the camera video. `24` frames per second (fps) by default. The applicable value range is from `1` (min) to `30` (max) frames per second.

### Returns

- [`VideoOptionsBuilder`](./VideoOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptionsBuilder = VideoOptions.builder();
videoOptionsBuilder.setCameraVideoFrameRate(30);
```

\
\
<a name="set-screen-share-frame-rate"></a>

## `setScreenShareFrameRate(screenShareFrameRate)`

### Description

Setter for the `screenShareFrameRate` field.

### Arguments

- `screenShareFrameRate`: [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Frame rate of the screen share. `8` frames per second (fps) by default. The applicable value range is from `1` (min) to `30` (max) frames per second.

### Returns

- [`VideoOptionsBuilder`](./VideoOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptionsBuilder = VideoOptions.builder();
videoOptionsBuilder.setScreenShareFrameRate(30);
```

\
\
<a name="set-device-id"></a>

## `setDeviceId(deviceId)`

### Description

Setter for the `deviceId` field.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - 
  Identifier of the preferred video input device.

### Returns

- [`VideoOptionsBuilder`](./VideoOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptionsBuilder = VideoOptions.builder();
videoOptionsBuilder.setDeviceId('my-preferred-device-id');
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `VideoOptions`.

### Arguments

- `none`

### Returns

- [`VideoOptions`](./VideoOptions) - Instance of the `VideoOptions`.

### Example

```javascript
let videoOptionsBuilder = VideoOptions.builder();
let videoOptions = videoOptionsBuilder.build();
```
