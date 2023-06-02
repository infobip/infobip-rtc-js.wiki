# `extends` [`Capturer<FileResponse>`](./Capturer)

This capturer is used to upload screenshots of participants' videos to the server (cloud). 
Its [`takeScreenshot`](./Capturer#take-screenshot) method resolves to a [`FileResponse`](./FileResponse)
containing the details about the uploaded screenshot. These details can then be used to retrieve the uploaded image 
from [WebRTC Files API](https://www.infobip.com/docs/api/channels/webrtc-calls/webrtc).
