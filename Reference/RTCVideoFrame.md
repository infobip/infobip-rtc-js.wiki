<a name="rtc-video-frame"></a>

## `type RTCVideoFrame = HTMLVideoElement | HTMLImageElement | HTMLCanvasElement | ImageBitmap`

### Description

Represents various formats a video frame can take,
including [`HTMLVideoElement`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement), [`HTMLImageElement`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement), [`HTMLCanvasElement`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement),
and [`ImageBitmap`](https://developer.mozilla.org/en-US/docs/Web/API/ImageBitmap).

### Example

```javascript
const image: HTMLImageElement = new Image()
const rtcVideoFrame: RTCVideoFrame = image
```
