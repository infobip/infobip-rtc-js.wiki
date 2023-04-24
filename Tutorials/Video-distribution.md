# WebRTC Video Distribution in Conference

When using conference, number of incoming video streams is limited, which are prioritized based on the user activity.
This document describes limits and processes which are used for video distribution.

When sending camera video, a technology called simulcast is used, which sends up to 3 layers of different resolution and
quality to our servers: high (720p), medium (360p) and low (180p). Screen share is always sent at the highest quality (
1080p). Our backend then determines whether to forward the stream to the other users and in which quality. This process
takes into the account user activity (which uses volume detection), streaming mode (determined by the video types) and
user platform.

There are three streaming modes currently available:

- Presentation mode - which is active when there is one screen share active
- Focus mode - which is the default mode and is active when there are no screen shares present
- Grid mode - legacy mode which displays all videos, disabled by default

The number of videos in each mode and their quality is determined by the SDK platform:

- Presentation
  - Displays 1 screen share in the highest quality
  - Displays screen sharing user's camera in low quality and 3 (web) or 1 (mobile) additional users' cameras in low quality
  - Screen sharing user's screen share and camera are pinned
  - If another user requests screen sharing, currently active screen share is removed and replaced by a new one. 
    Only one screen share can be active at the time. 
  - Additional camera streams are ordered based on user activity
- Focus
  - Displays 3 (web) or 1 (mobile) users' cameras in high quality
  - Displays additional 3 (web) or 0 (mobile) users' cameras in low quality
  - All streams are ordered based on user activity
- Grid
  - Legacy mode - available only on demand, replaces Focus mode
  - When number of videos is less than 2, displays all streams in high quality
  - When number of videos is less than 4, displays all streams in medium quality
  - Otherwise, displays all streams in low quality
  - All streams are ordered based on user activity

Ordering streams based on user activity is done by using volume detection. If user's microphone volume exceeds certain
threshold, the user is considered active/talking, thus user-talking event is sent and it's video feeds get prioritized (
which can change which video streams other users are receiving). Once user's microphone volume dips below the threshold,
user is no longer considered active/talking, so user-stopped-talking event is sent.

Changes in video subscriptions are automatically handled by the SDK. User will receive information on streams via the
user-camera-video-added, user-camera-video-removed, user-screenshare-added and user-screenshare-removed events, which
are enough to determine which mode user is currently in.
