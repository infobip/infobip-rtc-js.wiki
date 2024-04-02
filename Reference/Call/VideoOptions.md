- [`static builder(): VideoOptionsBuilder`](#builder)
- [`cameraOrientation(): CameraOrientation`](#camera-orientation)
- [`videoFilterFactory(): VideoFilterFactory`](#video-filter-factory)
- [`videoMode(): VideoMode`](#video-mode)
- [`cameraVideoFrameRate(): number`](#camera-video-frame-rate)
- [`screenShareFrameRate(): number`](#screen-share-frame-rate)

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
<a name="video-filter-factory"></a>

## `videoFilterFactory()`

### Description

Getter for the `videoFilterFactory` field.

### Arguments

- `none`

### Returns

- [`VideoFilterFactory`](./VideoFilterFactory) - Value of the `videoFilterFactory` field representing a creator function
  which, when called, returns a new object instance implementing the [`VideoFilter`](./VideoFilter) interface.

### Example

```javascript
let videoOptions = VideoOptions.builder()
        .setVideoFilterFactory(() => createVideoFilterImplementation())
        .build();
let videoFilterFactory = videoOptions.videoFilterFactory;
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
