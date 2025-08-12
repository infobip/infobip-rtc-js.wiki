- [`static builder(): VideoOptionsBuilder`](#builder)
- [`cameraOrientation(): CameraOrientation`](#camera-orientation)
- [`videoFilter(): VideoFilter`](#video-filter)
- [`videoMode(): VideoMode`](#video-mode)
- [`cameraVideoFrameRate(): number`](#camera-video-frame-rate)
- [`screenShareFrameRate(): number`](#screen-share-frame-rate)
- [`deviceId(): string`](#device-id)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `VideoOptions`.

### Arguments

- `none`

### Returns

- [`VideoOptionsBuilder`](./VideoOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptionsBuilder = VideoOptions.builder();
```

\
\
<a name="camera-orientation"></a>

## `cameraOrientation()`

### Description

Getter for the `cameraOrientation` field.

### Arguments

- `none`

### Returns

- [`CameraOrientation`](./CameraOrientation) - Value of the `cameraOrientation` field representing camera facing mode.

### Example

```javascript
let videoOptions = VideoOptions.builder()
    .setCameraOrientation(CameraOrientation.BACK)
    .build();
let cameraOrientation = videoOptions.cameraOrientation;
```

\
\
<a name="video-filter"></a>

## `videoFilter()`

### Description

Getter for the `videoFilter` field.

### Arguments

- `none`

### Returns

- [`VideoFilter`](./VideoFilter) - The value of the `videoFilter` field, which represents the video filter to be applied
  on the camera video stream.

### Example

```javascript
let videoFilter = createVideoFilterImplementation();
let videoOptions = VideoOptions.builder()
    .setVideoFilter(videoFilter)
    .build();
let videoFilter = videoOptions.videoFilter;
```

\
\
<a name="video-mode"></a>

## `videoMode()`

### Description

Getter for the `videoMode` field.

### Arguments

- `none`

### Returns

- [`VideoMode`](./VideoMode) - Value of the `videoMode` field representing a configuration used for video subscriptions
  in the call.

### Example

```javascript
let videoOptions = VideoOptions.builder()
        .setVideoMode(VideoMode.GRID)
        .build();
let videoMode = videoOptions.videoMode;
```

\
\
<a name="camera-video-frame-rate"></a>

## `cameraVideoFrameRate()`

### Description

Getter for the `cameraVideoFrameRate` field.

### Arguments

- `none`

### Returns

- [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Value of the `cameraVideoFrameRate` field representing the max frame rate of the camera video. The value ranges from `1` (min) to `30` (max) frames per second.

### Example

```javascript
let videoOptions = VideoOptions.builder()
        .setCameraVideoFrameRate(30)
        .build();
let cameraVideoFrameRate = videoOptions.videoMode.cameraVideoFrameRate;
```

\
\
<a name="screen-share-frame-rate"></a>

## `screenShareFrameRate()`

### Description

Getter for the `screenShareFrameRate` field.

### Arguments

- `none`

### Returns

- [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Value of the `screenShareFrameRate` field representing the max frame rate of the screen share. The value ranges from `1` (min) to `30` (max) frames per second.

### Example

```javascript
let videoOptions = VideoOptions.builder()
        .setScreenShareFrameRate(30)
        .build();
let cameraVideoFrameRate = videoOptions.videoMode.screenShareFrameRate;
```

\
\
<a name="device-id"></a>

## `deviceId()`

### Description

Getter for the `deviceId` field.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Value of the 
  `deviceId` field representing the identifier of the preferred video input device.

### Example

```javascript
let videoOptions = VideoOptions.builder()
        .deviceId('my-preferred-device-id')
        .build();
let deviceId = videoOptions.deviceId
```