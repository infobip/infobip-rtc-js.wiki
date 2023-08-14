# `extends` [`CallOptions`](./CallOptions)

- [`static builder(): WebrtcCallOptionsBuilder`](#builder)
- [`video(): boolean`](#video)
- [`videoOptions(): VideoOptions`](#video-options)
- [`customData(): CustomData`](#custom-data)
\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `WebrtcCallOptions`.

### Arguments

- `none`

### Returns

- [`WebrtcCallOptionsBuilder`](./WebrtcCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
let webrtcCallOptions = webrtcCallOptionsBuilder.build();
```

\
\
<a name="video"></a>

## `video()`

### Description

Getter for the `video` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
Value of the `video` field indicating whether the call should include local video.

### Example

```javascript
let webrtcCallOptions = WebrtcCallOptions.builder().setVideo(true).build();
console.log(`WebRTC call with video: ${webrtcCallOptions.video}`);
```

\
\
<a name="video-options"></a>

## `videoOptions()`

### Description

Getter for the `videoOptions` field.

### Arguments

- `none`

### Returns

- [`VideoOptions`](./VideoOptions) - Value of the `VideoOptions` field indicating what configuration should be used for
  the local video.

### Example

```javascript
let videoOptions = VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build();
let webrtcCallOptions = WebrtcCallOptions.builder().setVideo(true).setVideoOptions(videoOptions).build();
let webrtcCallVideoOptions = webrtcCallOptions.videoOptions;
```

\
\
<a name="custom-data"></a>

## `customData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`CustomData`](./CustomData) - Value of the `customData` field that is defined as an object of key-value string pairs.

### Example

```javascript
let webrtcCallOptions = WebrtcCallOptions.builder().setCustomData({"city": "New York"}).build();
console.log(`WebRTC call with customData options: ${JSON.stringify(webrtcCallOptions.customData)}`);
```
