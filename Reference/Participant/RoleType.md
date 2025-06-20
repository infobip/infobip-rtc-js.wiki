- [`DEFAULT`](#default)
- [`LISTENER`](#listener)
- [`MONITOR`](#monitor)
- [`ADVISOR`](#advisor)
- [`AUDITOR`](#auditor)

\
\
<a name="default"></a>

## `DEFAULT`

### Description

Role type value for [`DefaultRole`](./DefaultRole).
Participants with this role are visible and audible by everyone in the conference. If no specific role is provided when 
joining a participant into conference, this role type will be assigned to them.

\
\
<a name="listener"></a>

## `LISTENER`

### Description

Role type value for [`ListenerRole`](./ListenerRole).
Participants with this role have certain restrictions when it comes to sharing media - they cannot turn on their camera,
share their screen, unmute their microphone, or send DTMF. However, they can still send text through the data channel.

\
\
<a name="monitor"></a>

## `MONITOR`

### Description

Role type value for [`MonitorRole`](./MonitorRole).
Participants with this role are fully restricted from sharing media - they cannot turn on their camera, share their 
screen, unmute their microphone, send DTMF, or send text through data channel. Participants with this role are invisible
to others in the conference. As a result, remote participants will not receive a 
[`PARTICIPANT_JOINED`](./CallsApiEvent#participant-joined) event when a participant with this role joins. If a 
participant transitions from a visible role to Monitor, all participants to whom they should no longer be visible will 
receive a [`PARTICIPANT_LEFT`](./CallsApiEvent#participant-left) event. Also, if a participant transitions to this role
while their camera video, screen share, or audio is on, all of it will be disabled automatically, and participant will 
receive corresponding [`CAMERA_VIDEO_REMOVED`](./CallsApiEvent#camera-video-removed) or
[`SCREEN_SHARE_REMOVED`](./CallsApiEvent#screen-share-removed) events with reason
[`ROLE_CHANGED`](./VideoRemovalReaoson#role-changed).

\
\
<a name="advisor"></a>

## `ADVISOR`

### Description

Role type value for [`AdvisorRole`](./AdvisorRole).
Participants with this role are visible and audible only by a subset of participants who are specified in 
[`advise`](./AdvisorRole#advise) array. Additionally, they can only send text through data channel to participants in 
that array. They are invisible to other participants in the conference. As a result, remote participants will not
receive [`PARTICIPANT_JOINED`](./CallsApiEvent#participant-joined) events, nor will they be able to hear or see the 
audio and video content produced by participant with this role. If a participant transitions from a visible role to 
Advisor, all participants to whom they should no longer be visible will receive a 
[`PARTICIPANT_LEFT`](./CallsApiEvent#participant-left) event.

\
\
<a name="auditor"></a>

## `AUDITOR`

### Description

Role type value for [`AuditorRole`](./AuditorRole).
Participants with this role are fully restricted from sharing media - they cannot turn on their camera, share their
screen, unmute their microphone, send DTMF, or send text through data channel. Participants with this role are invisible
to others in the conference. As a result, remote participants will not receive a
[`PARTICIPANT_JOINED`](./CallsApiEvent#participant-joined) event when a participant with this role joins. If a
participant transitions from a visible role to Auditor, all participants to whom they should no longer be visible will
receive a [`PARTICIPANT_LEFT`](./CallsApiEvent#participant-left) event. Also, if a
participant transitions to this role while their camera video, screen share, or audio is on, all of it will be disabled
automatically, and participant will receive corresponding
[`CAMERA_VIDEO_REMOVED`](./CallsApiEvent#camera-video-removed) or
[`SCREEN_SHARE_REMOVED`](./CallsApiEvent#screen-share-removed) events with reason
[`ROLE_CHANGED`](./VideoRemovalReaoson#role-changed). The difference 
compared to [`MONITOR`](#monitor) is that this role can see all other participants, regardless of their role. For 
example, they can see Advisors (even if the particular Advisor is not advising them), Monitors, other Auditors,
as well as Listeners, and Default roles.