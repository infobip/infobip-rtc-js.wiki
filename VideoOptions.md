* [`static builder()`](#builder)
* [`cameraOrientation()`](#cameraOrientation)
\
\
<a name="builder"></a>
## `static builder()`

### Description
Creates builder instance used to build a new instance of `VideoOptions`.

### Arguments
none

### Returns
[`VideoOptionsBuilder`](./VideoOptionsBuilder) - instance of builder.

### Example
```
let videoOptionsBuilder = VideoOptions.builder();
let videoOptions = videoOptionsBuilder.build();
```
\
\
<a name="cameraOrientation"></a>
## `cameraOrientation()`

### Description
Getter for `cameraOrientation` field. 

### Arguments
none

### Returns
[`CameraOrientation`](./CameraOrientation) - Camera Orientation

### Example
```
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build();
console.log('Call with rear facing camera: %s', videoOptions.cameraOrientation);
```