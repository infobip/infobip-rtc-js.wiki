> **Note**: Your video filter implementation needs to implement this interface.
> For example implementations that fit common use cases, take a look at
> our [`RTC extensions library`](https://github.com/infobip/infobip-rtc-extensions-js).

- [`start(witdh: number, height: number, sourceFps: number, videoFilterManager: VideoFilterManager): Promise<MediaStreamVideoTrack>`](#start)
- [`applyFilter(frame: RTCVideoFrame): Promise<void>`](#apply-filter)
- [`stop(): Promise<void>`](#stop)

\
\
<a name="start"></a>

## `start(width, height, sourceFps, videoFilterManager)`

### Description

Initializes the video filter with the specified parameters and prepares to process video frames.

### Arguments

- `width`: [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) -
  The width of the source camera stream.
- `height`: [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) -
  The height of the source camera stream.
- `sourceFps`: [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number) -
  The framerate of the source camera stream.
- `videoFilterManager`: [`VideoFilterManager`](./VideoFilterManager) -
  The video filter manager currently using this video filter.

### Returns

- [`Promise<MediaStreamVideoTrack>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
  -Promise that resolves to the filtered video media track.

\
\
<a name="apply-filter"></a>

## `applyFilter(frame)`

### Description

Applies the video filter on a given input video frame.

### Arguments

- `frame`: [`RTCVideoFrame`](./RTCVideoFrame) -
  The frame on which the filter logic should be performed.

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves once the filtering logic has been applied to the input frame.

\
\
<a name="stop"></a>

## `stop()`

### Description

Stops the video filter. All associated resources should be deallocated as the video
filter may not be started again and the instance could be discarded.
A stopped filter may be started again, using the `start` method. This method is guaranteed to be
called exactly once after each invocation of `start`, including if the initialization fails.

### Arguments

- `none`

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves once all resources have been released.
