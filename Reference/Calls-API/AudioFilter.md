> **Note**: Your audio filter implementation needs to implement this interface.
> For example implementations that fit common use cases, take a look at
> our [`RTC extensions library`](https://github.com/infobip/infobip-rtc-extensions-js).

- [`apply(inputTrack: MediaStreamTrack): Promise<MediaStreamTrack>`](#apply)
- [`release(): Promise<void>`](#release)

\
\
<a name="apply"></a>

## `apply(inputTrack)`

### Description

Applies the audio filter on a given input track.

### Arguments

- `inputTrack`: [`MediaStreamTrack`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack) -
  A single media track within the audio stream to which the filter is being applied.

### Returns

- [`Promise<MediaStreamTrack>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
  -Promise that resolves to the filtered audio media track.

\
\
<a name="release"></a>

## `release()`

### Description

Called after the filter has been detached and no longer used. The method should release resources (if any) allocated by
the filter to avoid memory leaks.

### Arguments

- `none`

### Returns

- [`Promise<void>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - Promise
  that resolves once all resources have been released.
