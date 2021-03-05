* [`static builder()`](#builder)
* [`audio()`](#audio)
* [`video()`](#video)
\
\
<a name="builder"></a>
## `static builder()`

### Description
Creates builder instance used to build a new instance of `ConferenceOptions`.

### Arguments
none

### Returns
[`ConferenceOptionsBuilder`](./ConferenceOptionsBuilder) - instance of builder.

### Example
```
let conferenceOptionsBuilder = ConferenceOptions.builder();
let conferenceOptions = conferenceOptionsBuilder.build();
```
\
\
<a name="audio"></a>
## `audio()`

### Description
Getter for `audio` field. 

### Arguments
none

### Returns
`boolean` - Value of `audio` field.

### Example
```
let conferenceOptions = ConferenceOptions.builder().setAudio(false).build();
console.log('Conference call when audio is: %s', conferenceOptions.audio());
```

\
\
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
let conferenceOptions = ConferenceOptions.builder().setAudio(false).setVideo(false).build();
console.log('Conference call when video is: %s', conferenceOptions.video());
```
