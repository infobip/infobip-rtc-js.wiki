The video filter manager handles all frame encoding and decoding, and manages the lifecycle of video filters.
It ensures that video filter implementations only need to provide the image transformation logic and emit filtered
frames.

- [`getCurrentFramerate(): number`](#get-current-framerate)
- [`getVideoFilter(): VideoFilter`](#get-video-filter)
- [`configureFramerate(filterFps: number): void`](#configure-framerate)

\
\
<a name="get-current-framerate"></a>

## `getCurrentFramerate()`

### Description

Returns the effective framerate at which the currently active video filter produces frames.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="get-video-filter"></a>

## `getVideoFilter()`

### Description

Returns the inner video filter performing the filtering logic.

### Arguments

- `none`

### Returns

- [`VideoFilter`](./VideoFilter) - The currently contained video filter.

\
\
<a name="configure-framerate"></a>

## `configureFramerate(filterFps)`

### Description

Configures what framerate the video filter should request filtered frames with. Doesn't affect
the source framerate. The effective framerate is `min(sourceFramerate, filterFramerate)`.
If the filter is configured to operate on a lower framerate than the source generates, frameskipping
will occur. For example, if the source feed is 30 fps, while the video filter is configured to operate
at 15 fps, every second frame will be skipped to avoid hiccups while still meeting the requirements.

### Arguments

- `filterFps`: [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) - The
  requested framerate.

### Returns

- `N/A`
