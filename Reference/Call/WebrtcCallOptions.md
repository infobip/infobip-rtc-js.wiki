# `extends` [`CallOptions`](./CallOptions)

- [`static builder(): WebrtcCallOptionsBuilder`](#builder)
- [`video(): boolean`](#video)
- [`videoOptions(): VideoOptions`](#video-options)
- [`dataChannel(): boolean`](#data-channel)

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

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Value of
  the `video` field indicating whether the call should include local video.

### Example

```javascript
let webrtcCallOptions = WebrtcCallOptions.builder().setVideo(true).build();
let video = webrtcCallOptions.video;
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

- [`VideoOptions`](./VideoOptions) - Value of the `videoOptions` field indicating what configuration should be used for
  the local video.

### Example

```javascript
let webrtcCallOptions = WebrtcCallOptions.builder()
        .setVideo(true)
        .setVideoOptions(VideoOptions.builder().setCameraOrientation(CameraOrientation.BACK).build())
        .build();
let videoOptions = webrtcCallOptions.videoOptions;
```

\
\
<a name="data-channel"></a>

## `dataChannel()`

### Description

Getter for the `dataChannel` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  Value of the `dataChannel` field indicating whether the data channel should be created for the call.

### Example

```javascript
let webrtcCallOptions = WebrtcCallOptions.builder().setDataChannel(true).build();
let dataChannel = webrtcCallOptions.dataChannel;
```
