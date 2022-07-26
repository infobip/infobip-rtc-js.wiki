- [`RINGING`](#ringing)
- [`EARLY_MEDIA`](#early-media)
- [`ESTABLISHED`](#established)
- [`HANGUP`](#hangup)
- [`ERROR`](#error)
- [`CAMERA_VIDEO_ADDED`](#camera-video-added)
- [`CAMERA_VIDEO_UPDATED`](#camera-video-updated)
- [`CAMERA_VIDEO_REMOVED`](#camera-video-removed)
- [`SCREEN_SHARE_ADDED`](#screen-share-added)
- [`SCREEN_SHARE_REMOVED`](#screen-share-removed)
- [`CONFERENCE_JOINED`](#conference-joined)
- [`CONFERENCE_LEFT`](#conference-left)
- [`PARTICIPANT_JOINING`](#participant-joining)
- [`PARTICIPANT_JOINED`](#participant-joined)
- [`PARTICIPANT_MUTED`](#participant-muted)
- [`PARTICIPANT_UNMUTED`](#participant-unmuted)
- [`PARTICIPANT_DEAF`](#participant-deaf)
- [`PARTICIPANT_UNDEAF`](#participant-undeaf)
- [`PARTICIPANT_STARTED_TALKING`](#participant-started-talking)
- [`PARTICIPANT_STOPPED_TALKING`](#participant-stopped-talking)
- [`PARTICIPANT_LEFT`](#participant-left)
- [`PARTICIPANT_CAMERA_VIDEO_ADDED`](#participant-camera-video-added)
- [`PARTICIPANT_CAMERA_VIDEO_REMOVED`](#participant-camera-video-removed)
- [`PARTICIPANT_SCREEN_SHARE_ADDED`](#participant-screen-share-added)
- [`PARTICIPANT_SCREEN_SHARE_REMOVED`](#participant-screen-share-removed)
\
\
<a name="ringing"></a>

## `RINGING`

### Description

Event triggered when a call is ringing.

### Payload

```javascript
event = {}
```

\
\
<a name="early-media"></a>

## `EARLY_MEDIA`

### Description

Event triggered when there is media to be played before establishing a call.

### Payload

```javascript
event = {stream: MediaStream}
```

\
\
<a name="established"></a>

## `ESTABLISHED`

### Description

Event triggered when a call is established.

### Payload

```javascript
event = {stream: MediaStream}
```

\
\
<a name="hangup"></a>

## `HANGUP`

### Description

Event triggered when a call has been hung up.
This covers both normal hang up and when a call has been hung up because of an error.

### Payload

```javascript
event = {id: string, name: string, description: string}
```

\
\
<a name="error"></a>

## `ERROR`

### Description

Event triggered when a call has encountered an error which does not hang up the call.

### Payload

```javascript
event = {id: string, name: string, description: string}
```

\
\
<a name="camera-video-added"></a>

## `CAMERA_VIDEO_ADDED`

### Description

Event triggered when camera video has been added locally on a call.

### Payload

```javascript
event = {stream: MediaStream}
```

\
\
<a name="camera-video-updated"></a>

## `CAMERA_VIDEO_UPDATED`

### Description

Event triggered when camera video has been updated (in any way changed) locally on a call.

### Payload

```javascript
event = {stream: MediaStream}
```

\
\
<a name="camera-video-removed"></a>

## `CAMERA_VIDEO_REMOVED`

### Description

Event triggered when camera video has been removed locally on a call.

### Payload

```javascript
event = {}
```

\
\
<a name="screen-share-added"></a>

## `SCREEN_SHARE_ADDED`

### Description

Event triggered when screen sharing has been started locally on a call.

### Payload

```javascript
event = {stream: MediaStream}
```

\
\
<a name="screen-share-removed"></a>

## `SCREEN_SHARE_REMOVED`

### Description

Event triggered when screen sharing has been stopped locally on a call.

### Payload

```javascript
event = {}
```

\
\
<a name="conference-joined"></a>

## `CONFERENCE_JOINED`

### Description

Event triggered when the call has been added into a conference.

### Payload

```javascript
event = {id: string, name: string, participants: Participant[]}
```

\
\
<a name="conference-left"></a>

## `CONFERENCE_LEFT`

### Description

Event triggered when the call has been removed from a conference.

### Payload

```javascript
event = {id: string, name: string, description: string}
```

\
\
<a name="participant-joining"></a>

## `PARTICIPANT_JOINING`

### Description

Event triggered when another participant is being added to the conference.

### Payload

```javascript
event = {participant: Participant}
```

\
\
<a name="participant-joined"></a>

## `PARTICIPANT_JOINED`

### Description

Event triggered when another participant has been added to the conference.

### Payload

```javascript
event = {participant: Participant}
```

\
\
<a name="participant-left"></a>

## `PARTICIPANT_LEFT`

### Description

Event triggered when another participant has left the conference.

### Payload

```javascript
event = {participant: Participant}
```

\
\
<a name="participant-muted"></a>

## `PARTICIPANT_MUTED`

### Description

Event triggered when another participant has been muted in the conference.

### Payload

```javascript
event = {participant: Participant}
```

\
\
<a name="participant-unmuted"></a>

## `PARTICIPANT_UNMUTED`

### Description

Event triggered when another participant has been unmuted in the conference.

### Payload

```javascript
event = {participant: Participant}
```

\
\
<a name="participant-deaf"></a>

## `PARTICIPANT_DEAF`

### Description

Event triggered when another participant has been deafened in the conference.

### Payload

```javascript
event = {participant: Participant}
```

\
\
<a name="participant-undeaf"></a>

## `PARTICIPANT_UNDEAF`

### Description

Event triggered when another participant has been undeafened in the conference.

### Payload

```javascript
event = {participant: Participant}
```

\
\
<a name="participant-started-talking"></a>

## `PARTICIPANT_STARTED_TALKING`

### Description

Event triggered when another participant starts talking in the conference.

### Payload

```javascript
event = {participant: Participant}
```

\
\
<a name="participant-stopped-talking"></a>

## `PARTICIPANT_STOPPED_TALKING`

### Description

Event triggered when another participant stops talking in the conference.

### Payload

```javascript
event = {participant: Participant}
```

\
\
<a name="participant-camera-video-added"></a>

## `PARTICIPANT_CAMERA_VIDEO_ADDED`

### Description

Event triggered when another participant has added their camera video to the conference.

### Payload

```javascript
event = {participant: Participant, stream: MediaStream}
```

\
\
<a name="participant-camera-video-removed"></a>

## `PARTICIPANT_CAMERA_VIDEO_REMOVED`

### Description

Event triggered when another participant has removed their camera video from the conference.

### Payload

```javascript
event = {participant: Participant}
```

\
\
<a name="participant-screen-share-added"></a>

## `PARTICIPANT_SCREEN_SHARE_ADDED`

### Description

Event triggered when another participant has shared their screen to the conference.

### Payload

```javascript
event = {participant: Participant, stream: MediaStream}
```

\
\
<a name="participant-screen-share-removed"></a>

## `PARTICIPANT_SCREEN_SHARE_REMOVED`

### Description

Event triggered when another participant has removed their shared screen from the conference.

### Payload

```javascript
event = {participant: Participant}
```
