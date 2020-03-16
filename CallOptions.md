* [`static builder()`](#builder)
* [`video()`](#video)
* [`customData()`](#customData)

<a name="builder"></a>
## `static builder()`

### Description
Creates builder instance used to build new instance of `CallOptions`.

### Arguments
none

### Returns
[`CallOptionsBuilder`](./CallOptionsBuilder) - instance of builder.

### Example
```
let callOptionsBuilder = CallOptions.builder();
let callOptions = callOptionsBuilder.build();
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
let callOptions = CallOptions.builder().setVideo(true).build();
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
let callOptions = CallOptions.builder().setCustomData({city: "New York"}).build();
Log.d("WebRTC", "Call with call options: customData=" + JSON.stringify(callOptions.customData));
```

