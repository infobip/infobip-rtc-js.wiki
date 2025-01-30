- [`id`](#id)
- [`name`](#name)
- [`size`](#size)
- [`fileFormat`](#file-format)
- [`creationTime`](#creation-time)

\
\
<a name="id"></a>

## `id` : [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)

A unique file identifier used to download or delete the file from the cloud using [WebRTC Files API](https://www.infobip.com/docs/api/channels/webrtc-calls/webrtc).

\
\
<a name="name"></a>

## `name` : [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)

The name of the uploaded file.

\
\
<a name="size"></a>

## `size` : [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

The size of the uploaded file (in bytes).

\
\
<a name="file-format"></a>

## `fileFormat` : [`FileFormat`](./FileFormat)

The format of the uploaded file (currently supported formats are `PNG` and `JPEG`).

\
\
<a name="creation-time"></a>

## `creationTime` : [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)

Represents the date and time at which the file was created.
