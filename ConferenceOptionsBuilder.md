* [`setAudio(_audio: boolean)`](#setAudio)
* [`setVideo(_video: boolean)`](#setVideo)
* [`build()`](#build)
\
\
<a name="setAudio"></a>
## `setAudio(audio)`

### Description
Setter for `audio` field.

### Arguments
`audio`: *boolean* - `true` if the user's microphone should be enabled at the start of the conference, `false` if it should be muted. Default value is `true`. Note, access to the microphone will still be requested even if audio is `false`.

### Returns
[`ConferenceOptionsBuilder`](./ConferenceOptionsBuilder) - instance of builder.

### Example
```
let conferenceOptionsBuilder = ConferenceOptions.builder();
conferenceOptionsBuilder.setAudio(false);
```
\
\
<a name="setVideo"></a>
## `setVideo(video)`

### Description
Setter for `video` field.

### Arguments
`video`: *boolean* - `true` if the user's camera should be turned on at the start of the conference, `false` if it should not be turned on. The default value is `false`.

### Returns
[`ConferenceOptionsBuilder`](./ConferenceOptionsBuilder) - instance of builder.

### Example
```
let conferenceOptionsBuilder = ConferenceOptions.builder();
conferenceOptionsBuilder.setVideo(false);
```
\
\
<a name="build"></a>
## `build()`

### Description
Builds a new instance of `ConferenceOptions`.

### Arguments
none

### Returns
[`ConferenceOptions`](./ConferenceOptions) - instance of `ConferenceOptions`.

### Example
```
let conferenceOptionsBuilder = ConferenceOptions.builder();
let conferenceOptions = conferenceOptionsBuilder.build();
```
