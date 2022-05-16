There are few ways in which you can get our SDK. We publish it as an NPM package and as a standalone JS file hosted on a
CDN.

If you want to add it as an NPM dependency, run the following:

```bash
npm install infobip-rtc --save
```

After which you would use it in your project like this:

```javascript
let InfobipRTC = require('infobip-rtc');
```

or as ES6 import:

```javascript
import {InfobipRTC} from "infobip-rtc";
```

You can include our distribution file in your JavaScript from our CDN:

```html

<script src="//rtc.cdn.infobip.com/0.2.7/infobip.rtc.js"></script>
```

The latest tag is also available:

```html

<script src="//rtc.cdn.infobip.com/latest/infobip.rtc.js"></script>
```
