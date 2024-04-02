- [`setCameraOrientation(_cameraOrientation: CameraOrientation): VideoOptionsBuilder`](#set-camera-orientation)
- [`setVideoFilterFactory(videoFilterFactory: VideoFilterFactory): VideoOptionsBuilder`](#set-video-filter-factory)
- [`setVideoMode(videoMode: VideoMode): VideoOptionsBuilder`](#set-video-mode)
- [`setCameraVideoFrameRate(cameraVideoFrameRate: number): VideoOptionsBuilder`](#set-camera-video-frame-rate)
- [`setScreenShareFrameRate(screenShareFrameRate: number): VideoOptionsBuilder`](#set-screen-share-frame-rate)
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
<a name="set-video-filter-factory"></a>

## `setVideoFilterFactory(videoFilterFactory)`

### Description

Setter for the `videoFilterFactory` field.

### Arguments

- `videoFilterFactory`: [`VideoFilterFactory`](./VideoFilterFactory) - Creator function which, when called, returns a
  new object instance implementing the [`VideoFilter`](./VideoFilter) interface.

### Returns

- [`VideoOptionsBuilder`](./VideoOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptionsBuilder = VideoOptions.builder();
videoOptionsBuilder.setVideoFilterFactory(() => createVideoFilterImplementation());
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
