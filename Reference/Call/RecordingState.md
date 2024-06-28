- [`callRecording?: RecordingType`](#call-recording)
- [`dialogRecording?: RecordingType`](#dialog-recording)
- [`conferenceRecording?: RecordingType`](#conference-recording)

\
\
<a name="call-recording"></a>

## `callRecording`

### Description

This value indicates the recording type of the call that is being recorded, and it is represented by a
[RecordingType](./RecordingType) value.
The value is updated on [`CALL_RECORDING_STARTED`](./CallsApiEvent#call-recording-started) and [`CALL_RECORDING_STOPPED`](./CallsApiEvent#call-recording-stopped) events.

\
\
<a name="dialog-recording"></a>

## `dialogRecording`

### Description

This value indicates the recording type of the dialog that is being recorded, and it is represented by a
[RecordingType](./RecordingType) value.
The value is updated on [`DIALOG_RECORDING_STARTED`](./CallsApiEvent#dialog-recording-started) and [`DIALOG_RECORDING_STOPPED`](./CallsApiEvent#dialog-recording-stopped) events.

\
\
<a name="conference-recording"></a>

## `conferenceRecording`

### Description

This value indicates the recording type of the conference that is being recorded, and it is represented by a
[RecordingType](./RecordingType) value.
The value is updated on [`CONFERENCE_RECORDING_STARTED`](./CallsApiEvent#conference-recording-started) and [`CONFERENCE_RECORDING_STOPPED`](./CallsApiEvent#conference-recording-stopped) events.
