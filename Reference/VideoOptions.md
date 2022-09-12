- [`static builder(): VideoOptionsBuilder`](#builder)
- [`cameraOrientation(): CameraOrientation`](#camera-orientation)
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
