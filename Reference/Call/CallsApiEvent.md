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
- [`ROOM_JOINED`](#room-joined)
- [`ROOM_LEFT`](#room-left)
- [`CONFERENCE_JOINED`](#conference-joined)
- [`CONFERENCE_LEFT`](#conference-left)
- [`PARTICIPANT_JOINING`](#participant-joining)
- [`PARTICIPANT_JOINED`](#participant-joined)
- [`PARTICIPANT_MUTED`](#participant-muted)
- [`PARTICIPANT_UNMUTED`](#participant-unmuted)
- [`PARTICIPANT_DISCONNECTED`](#participant-disconnected)
- [`PARTICIPANT_RECONNECTED`](#participant-reconnected)
- [`PARTICIPANT_DEAF`](#participant-deaf)
- [`PARTICIPANT_UNDEAF`](#participant-undeaf)
- [`PARTICIPANT_BLINDED`](#participant-blinded)
- [`PARTICIPANT_UNBLINDED`](#participant-unblinded)
- [`PARTICIPANT_STARTED_TALKING`](#participant-started-talking)
- [`PARTICIPANT_STOPPED_TALKING`](#participant-stopped-talking)
- [`PARTICIPANT_LEFT`](#participant-left)
- [`PARTICIPANT_CAMERA_VIDEO_ADDED`](#participant-camera-video-added)
- [`PARTICIPANT_CAMERA_VIDEO_REMOVED`](#participant-camera-video-removed)
- [`PARTICIPANT_SCREEN_SHARE_ADDED`](#participant-screen-share-added)
- [`PARTICIPANT_SCREEN_SHARE_REMOVED`](#participant-screen-share-removed)
- [`REMOTE_DISCONNECTED`](#remote-disconnected)
- [`REMOTE_RECONNECTED`](#remote-reconnected)
- [`REMOTE_MUTED`](#remote-muted)
- [`REMOTE_UNMUTED`](#remote-unmuted)
- [`REMOTE_CAMERA_VIDEO_ADDED`](#remote-camera-video-added)
- [`REMOTE_CAMERA_VIDEO_REMOVED`](#remote-camera-video-removed)
- [`REMOTE_SCREEN_SHARE_ADDED`](#remote-screen-share-added)
- [`REMOTE_SCREEN_SHARE_REMOVED`](#remote-screen-share-removed)
- [`NETWORK_QUALITY_CHANGED`](#network-quality-changed)
- [`REMOTE_NETWORK_QUALITY_CHANGED`](#remote-network-quality-changed)
- [`PARTICIPANT_NETWORK_QUALITY_CHANGED`](#participant-network-quality-changed)
- [`DIALOG_JOINED`](#dialog-joined)
- [`DIALOG_LEFT`](#dialog-left)
- [`RECONNECTING`](#reconnecting)
- [`RECONNECTED`](#reconnected)
- [`CALL_RECORDING_STARTED`](#call-recording-started)
- [`CALL_RECORDING_STOPPED`](#call-recording-stopped)
- [`CONFERENCE_RECORDING_STARTED`](#conference-recording-started)
- [`CONFERENCE_RECORDING_STOPPED`](#conference-recording-stopped)
- [`DIALOG_RECORDING_STARTED`](#dialog-recording-started)
- [`DIALOG_RECORDING_STOPPED`](#dialog-recording-stopped)
- [`ROOM_RECORDING_STARTED`](#room-recording-started)
- [`ROLE_CHANGED`](#role-changed)
- [`PARTICIPANT_ROLE_CHANGED`](#participant-role-changed)
- [`TALKING_WHILE_MUTED`](#talking-while-muted)
- [`STARTED_TALKING`](#started-talking)
- [`STOPPED_TALKING`](#stopped-talking)
- [`MESSAGE_RECEIVED`](#message-received)
- [`MACHINE_DETECTION_FINISHED`](#machine-detection-finished)
- [`MACHINE_DETECTION_FAILED`](#machine-detection-failed)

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
event = { stream: MediaStream }
```

\
\
<a name="established"></a>

## `ESTABLISHED`

### Description

Event triggered when a call is established.

### Payload

```javascript
event = { stream: MediaStream }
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
event = { errorCode: ErrorCode, totalMediaStats: TotalMediaStats }
```

\
\
<a name="error"></a>

## `ERROR`

### Description

Event triggered when a call has encountered an error which does not hang up the call.

### Payload

```javascript
event = { errorCode: ErrorCode }
```

\
\
<a name="camera-video-added"></a>

## `CAMERA_VIDEO_ADDED`

### Description

Event triggered when camera video has been added locally on a call.

### Payload

```javascript
event = { stream: MediaStream }
```

\
\
<a name="camera-video-updated"></a>

## `CAMERA_VIDEO_UPDATED`

### Description

Event triggered when camera video has been updated (in any way changed) locally on a call.

### Payload

```javascript
event = { stream: MediaStream }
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
event = { stream: MediaStream }
```

\
\
<a name="screen-share-removed"></a>

## `SCREEN_SHARE_REMOVED`

### Description

Event triggered when screen sharing has been stopped locally on a call.

### Payload

```javascript
event = { reason: VideoRemovalReason }
```

\
\
<a name="room-joined"></a>

## `ROOM_JOINED`

### Description

Event triggered when the participant has joined a room.

### Payload

```javascript
event = { id: string, name: string, participants: Participant[], stream: MediaStream, recordingType: RecordingType }
```

\
\
<a name="room-left"></a>

## `ROOM_LEFT`

### Description

Event triggered when the participant has left a room.

### Payload

```javascript
event = { errorCode: ErrorCode, totalMediaStats: TotalMediaStats }
```

\
\
<a name="conference-joined"></a>

## `CONFERENCE_JOINED`

### Description

Event triggered when the call has been added into a conference.

### Payload

```javascript
event = { id: string, name: string, participants: Participant[], recordingType: RecordingType }
```

\
\
<a name="conference-left"></a>

## `CONFERENCE_LEFT`

### Description

Event triggered when the call has left a conference.

### Payload

```javascript
event = { errorCode: ErrorCode }
```

\
\
<a name="participant-joining"></a>

## `PARTICIPANT_JOINING`

### Description

Event triggered when another participant is being added to the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-joined"></a>

## `PARTICIPANT_JOINED`

### Description

Event triggered when another participant has been added to the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-left"></a>

## `PARTICIPANT_LEFT`

### Description

Event triggered when another participant has left the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-muted"></a>

## `PARTICIPANT_MUTED`

### Description

Event triggered when another participant has been muted in the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-unmuted"></a>

## `PARTICIPANT_UNMUTED`

### Description

Event triggered when another participant has been unmuted in the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-disconnected"></a>

## `PARTICIPANT_DISCONNECTED`

### Description

Event triggered when another participant has been disconnected in the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-reconnected"></a>

## `PARTICIPANT_RECONNECTED`

### Description

Event triggered when another participant has been reconnected in the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-deaf"></a>

## `PARTICIPANT_DEAF`

### Description

Event triggered when another participant has been deafened in the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-undeaf"></a>

## `PARTICIPANT_UNDEAF`

### Description

Event triggered when another participant has been undeafened in the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-blinded"></a>

## `PARTICIPANT_BLINDED`

### Description

Event triggered when another participant has been blinded in the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-unblinded"></a>

## `PARTICIPANT_UNBLINDED`

### Description

Event triggered when another participant has been unblinded in the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-started-talking"></a>

## `PARTICIPANT_STARTED_TALKING`

### Description

Event triggered when another participant starts talking in the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-stopped-talking"></a>

## `PARTICIPANT_STOPPED_TALKING`

### Description

Event triggered when another participant stops talking in the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-camera-video-added"></a>

## `PARTICIPANT_CAMERA_VIDEO_ADDED`

### Description

Event triggered when another participant has added their camera video to the conference or room.

### Payload

```javascript
event = { participant: Participant, stream: MediaStream }
```

\
\
<a name="participant-camera-video-removed"></a>

## `PARTICIPANT_CAMERA_VIDEO_REMOVED`

### Description

Event triggered when another participant has removed their camera video from the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="participant-screen-share-added"></a>

## `PARTICIPANT_SCREEN_SHARE_ADDED`

### Description

Event triggered when another participant has shared their screen to the conference or room.

### Payload

```javascript
event = { participant: Participant, stream: MediaStream }
```

\
\
<a name="participant-screen-share-removed"></a>

## `PARTICIPANT_SCREEN_SHARE_REMOVED`

### Description

Event triggered when another participant has removed their shared screen from the conference or room.

### Payload

```javascript
event = { participant: Participant }
```

\
\
<a name="remote-disconnected"></a>

## `REMOTE_DISCONNECTED`

### Description

Event triggered when the remote user has been disconnected.

### Payload

```javascript
event = {}
```

\
\
<a name="remote-reconnected"></a>

## `REMOTE_RECONNECTED`

### Description

Event triggered when the remote user has been reconnected.

### Payload

```javascript
event = {}
```

\
\
<a name="remote-muted"></a>

## `REMOTE_MUTED`

### Description

Event triggered when the remote user has been muted.

### Payload

```javascript
event = {}
```

\
\
<a name="remote-unmuted"></a>

## `REMOTE_UNMUTED`

### Description

Event triggered when the remote user has been unmuted.

### Payload

```javascript
event = {}
```

\
\
<a name="remote-camera-video-added"></a>

## `REMOTE_CAMERA_VIDEO_ADDED`

### Description

Event triggered when the remote user has added their camera video.

### Payload

```javascript
event = { stream: MediaStream }
```

\
\
<a name="remote-camera-video-removed"></a>

## `REMOTE_CAMERA_VIDEO_REMOVED`

### Description

Event triggered when the remote user has removed their camera video.

### Payload

```javascript
event = {}
```

\
\
<a name="remote-screen-share-added"></a>

## `REMOTE_SCREEN_SHARE_ADDED`

### Description

Event triggered when the remote user has shared their screen.

### Payload

```javascript
event = { stream: MediaStream }
```

\
\
<a name="remote-screen-share-removed"></a>

## `REMOTE_SCREEN_SHARE_REMOVED`

### Description

Event triggered when the remote user has removed their screen share.

### Payload

```javascript
event = {}
```

\
\
<a name="network-quality-changed"></a>

## `NETWORK_QUALITY_CHANGED`

### Description

Event triggered when the participant's network quality has changed.

### Payload

```javascript
event = { networkQuality: NetworkQuality, currentMediaStats: CurrentMediaStats }
```

\
\
<a name="remote-network-quality-changed"></a>

## `REMOTE_NETWORK_QUALITY_CHANGED`

### Description

Event triggered when remote participant's network quality has changed.

### Payload

```javascript
event = { networkQuality: NetworkQuality };
```

\
\
<a name="participant-network-quality-changed"></a>

## `PARTICIPANT_NETWORK_QUALITY_CHANGED`

### Description

Event triggered when one of the participant's network quality has changed.

### Payload

```javascript
event = { participant: Participant, networkQuality: NetworkQuality };
```

\
\
<a name="dialog-joined"></a>

## `DIALOG_JOINED`

### Description

Event triggered when the call joins a dialog.

### Payload

```javascript
event = { id: string, remote: Participant, recordingType: RecordingType }
```

\
\
<a name="dialog-left"></a>

## `DIALOG_LEFT`

### Description

Event triggered when the call leaves the dialog.

### Payload

```javascript
event = { errorCode: ErrorCode }
```

\
\
<a name="reconnecting"></a>

## `RECONNECTING`

### Description

Event triggered when the call initiates reconnecting process.

### Payload

```javascript
event = {}
```

\
\
<a name="reconnected"></a>

## `RECONNECTED`

### Description

Event triggered when the call has been successfully reconnected.

### Payload

```javascript
event = {}
```

\
\
<a name="call-recording-started"></a>

## `CALL_RECORDING_STARTED`

### Description

Event triggered when call recording has been started.

### Payload

```javascript
event = { recordingType: RecordingType }
```

\
\
<a name="call-recording-stopped"></a>

## `CALL_RECORDING_STOPPED`

### Description

Event triggered when call recording has been stopped.

### Payload

```javascript
event = {}
```

\
\
<a name="conference-recording-started"></a>

## `CONFERENCE_RECORDING_STARTED`

### Description

Event triggered when conference recording has been started.

### Payload

```javascript
event = { recordingType: RecordingType }
```

\
\
<a name="conference-recording-stopped"></a>

## `CONFERENCE_RECORDING_STOPPED`

### Description

Event triggered when conference recording has been stopped.

### Payload

```javascript
event = {}
```

\
\
<a name="dialog-recording-started"></a>

## `DIALOG_RECORDING_STARTED`

### Description

Event triggered when dialog recording has been started.

### Payload

```javascript
event = { recordingType: RecordingType }
```

\
\
<a name="dialog-recording-stopped"></a>

## `DIALOG_RECORDING_STOPPED`

### Description

Event triggered when dialog recording has been stopped.

### Payload

```javascript
event = {}
```

\
\
<a name="room-recording-started"></a>

## `ROOM_RECORDING_STARTED`

### Description

Event triggered when a Room recording has been started.

### Payload

```javascript
event = { recordingType: RecordingType }
```

\
\
<a name="role-changed"></a>

## `ROLE_CHANGED`

### Description

Event triggered when the role of local participant has been changed.

\
\
<a name="participant-role-changed"></a>

## `PARTICIPANT_ROLE_CHANGED`

### Description

Event triggered when another participant's role has been changed.

\
\
<a name="talking-while-muted"></a>

## `TALKING_WHILE_MUTED`

### Description

Event triggered when microphone activity is detected while muted in the call.

\
\
<a name="started-talking"></a>

## `STARTED_TALKING`

### Description

Event triggered when local participant starts talking in a conference or room.

\
\
<a name="stopped-talking"></a>

## `STOPPED_TALKING`

### Description

Event triggered when local participant stops talking in a conference or room.

\
\
<a name="message-received"></a>

## `MESSAGE_RECEIVED`

### Description

Event triggered when a message is received. A message can be sent to a specific application call by invoking
the [Calls API endpoint](https://www.infobip.com/docs/api/channels/voice/calls/call-legs/call-send-message).
Alternatively, messages can be sent to all WebRTC participants in a conference or dialog by using the Calls API methods
for sending a message to
a [conference](https://www.infobip.com/docs/api/channels/voice/calls/conference-calls/conference-send-message) or
a [dialog](https://www.infobip.com/docs/api/channels/voice/calls/dialog-calls/dialog-send-message).

\
\
<a name="machine-detection-finished"></a>

## `MACHINE_DETECTION_FINISHED`

### Description

Event triggered
when [Automated Machine Detection (AMD)](https://www.infobip.com/docs/voice-and-video/calls#automated-machine-detection-understanding-calls-api)
has finished successfully. This event provides the detection result indicating whether a human or a machine answered the
call and a map of confidence scores for each detection class.

### Payload

```javascript
event = { detectionResult: string, confidenceRating: ConfidenceRating }
```

\
\
<a name="machine-detection-failed"></a>

## `MACHINE_DETECTION_FAILED`

### Description

Event triggered
when [Automated Machine Detection (AMD)](https://www.infobip.com/docs/voice-and-video/calls#automated-machine-detection-understanding-calls-api)
has failed containing the reason for the failure.

### Payload

```javascript
event = { reason: string }
```
