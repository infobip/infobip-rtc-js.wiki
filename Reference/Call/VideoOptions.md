- [`static builder(): VideoOptionsBuilder`](#builder)
- [`cameraOrientation(): CameraOrientation`](#camera-orientation)
- [`videoFilterFactory(): VideoFilterFactory`](#video-filter-factory)
- [`videoMode(): VideoMode`](#video-mode)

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
let videoOptions = videoOptionsBuilder.build();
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
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build();
console.log(`Call with rear facing camera: ${videoOptions.cameraOrientation}`);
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
let videoOptions = VideoOptions.builder().setVideoFilterFactory(() => createVideoFilterImplementation()).build();

let createVideoFilter = videoOptions.videoFilterFactory;
let videoFilter = createVideoFilter();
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

- [`VideoMode`](./VideoMode) - Value of the `videoMode` field.

### Example

```javascript
let videoOptions = VideoOptions.builder().setVideoMode(VideoMode.PRESENTATION).build();
console.log(`The current video mode is: ${videoOptions.videoMode}`);
```
