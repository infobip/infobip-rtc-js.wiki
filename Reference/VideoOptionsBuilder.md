- [`setCameraOrientation(_cameraOrientation: CameraOrientation): VideoOptionsBuilder`](#set-camera-orientation)
- [`setVideoFilterFactory(videoFilterFactory: VideoFilterFactory): VideoOptionsBuilder`](#set-video-filter-factory)
- [`build()`](#build)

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

- `videoFilterFactory`: [`VideoFilterFactory`](./Calls-API/VideoFilterFactory) - Creator function which,
  when called, returns a new object instance implementing the [`VideoFilter`](./Calls-API/VideoFilter) interface.

### Returns

- [`VideoOptionsBuilder`](./VideoOptionsBuilder) - Instance of the builder.

### Example

```javascript
let videoOptionsBuilder = VideoOptions.builder();
videoOptionsBuilder.setVideoFilterFactory(() => createVideoFilterImplementation());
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
