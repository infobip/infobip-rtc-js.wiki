# `extends` [`WebrtcCapturer<string>`](./WebrtcCapturer)

This capturer is used to create screenshots of current user's or remote's videos. Its 
[`takeLocalScreenshot`](./WebrtcCapturer#take-local-screenshot) and [`takeRemoteScreenshot`](./WebrtcCapturer#take-remote-screenshot)
methods both resolve to a [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) 
containing the [data URL](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URLs) of the screenshot, 
which can be used to embed the screenshot into HTML or download it.
