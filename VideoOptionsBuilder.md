* [`setCameraOrientation(_cameraOrientation: CameraOrientation)`](#setCameraOrientation)
* [`build()`](#build)
\
\
<a name="setCameraOrientation"></a>
## `setCameraOrientation(cameraOrientation)`

### Description
Setter for `cameraOrientation` field. 

### Arguments
`cameraOrientation`: *CameraOrientation* - set to [`CameraOrientation`](./CameraOrientation).BACK if the rear facing camera is preferred as a video source on a mobile device. If not set, then the default value is [`CameraOrientation`](./CameraOrientation).FRONT which will prefer the front facing camera

### Returns
[`VideoOptionsBuilder`](./VideoOptionsBuilder) - instance of builder.

### Example
```
let videoOptionsBuilder = VideoOptions.builder();
videoOptionsBuilder.setCameraOrientation(CameraOrientation.BACK);
```
\
\
<a name="build"></a>
## `build()`

### Description
Builds a new instance of `VideoOptions`.

### Arguments
none

### Returns
[`VideoOptions`](./VideoOptions) - instance of `VideoOptions`.

### Example
```
let videoOptionsBuilder = VideoOptions.builder();
let videoOptions = videoOptionsBuilder.build();
```