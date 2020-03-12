* [`constructor([private _video: boolean], [private _customData?: any])`](#constructor)
* [`video()`](#video)
* [`customData()`](#customData)

<a name="constructor"></a>
## `constructor([video], [customData])`

### Description
Creates new instance using given parameters.

### Arguments
* `[video=true]`: *boolean* - true if we should enable video for this call. This option is not mandatory. If not set, we consider that video is not enabled.
* `[customData=undefined]`: *any* - object containing custom data. This option is not mandatory. If not set, we consider that there are no custom data. This object will be forwarded to the other peer in [`IncomingCallEvent`](./IncomingCallEvent.md). In case of [`callDynamicDestination`](./InfobipRTC#callDynamicDestination) method this is object that we will pass to your HTTP API when dynamically resolving destination.

### Returns
[`CallOptions`](./CallOptions.md) - Created instance.

### Example
```
let callOptions = new CallOptions(true, {city: "New York"}});
```

<a name="video"></a>
## `video()`

### Description
Getter for `video` field.

### Arguments
none

### Returns
`boolean` - Value of `video` field.

### Example
```
let callOptions = new CallOptions(true);
Log.d("WebRTC", "Call with video=" + callOptions.video);
```

<a name="customData"></a>
## `customData()`

### Description
Getter for `customData` field.

### Arguments
none

### Returns
`any` - Value of `customData` field.

### Example
```
let callOptions = new CallOptions(false, {city: "New York"}});
Log.d("WebRTC", "Call with call options: customData=" + JSON.stringify(callOptions.customData));
```
