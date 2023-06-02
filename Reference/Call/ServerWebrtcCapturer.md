# `extends` [`WebrtcCapturer<FileResponse>`](./WebrtcCapturer)

This capturer is used to upload screenshots of current user's or remote's videos to the server (cloud). Its
[`takeLocalScreenshot`](./WebrtcCapturer#take-local-screenshot) and [`takeRemoteScreenshot`](./WebrtcCapturer#take-remote-screenshot)
methods both resolve to a [`FileResponse`](./FileResponse) containing the details about the uploaded screenshot. 
These details can then be used to retrieve the uploaded image from
[WebRTC Files API](https://www.infobip.com/docs/api/channels/webrtc-calls/webrtc).
