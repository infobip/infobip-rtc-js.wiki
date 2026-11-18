- [`connect()`](#connect)
- [`disconnect()`](#disconnect)
- [`connectedUser()`](#connected-user)
- [`on(eventName: string, eventHandler: any)`](#on)
- [`removeListener(eventName: string, eventHandler: any)`](#remove-listener)

### Calls

- [`callApplication(callsConfigurationId: string, options?: ApplicationCallOptions): ApplicationCall`](#call-application)
- [`callWebrtc(identity: string, options?: WebrtcCallOptions): WebrtcCall`](#call-webrtc)
- [`callPhone(phoneNumber: string, phoneCallOptions?: PhoneCallOptions): PhoneCall`](#call-phone)
- [`callViber(phoneNumber: string, from: string, viberCallOptions?: ViberCallOptions): ViberCall`](#call-viber)
- [`callWhatsApp(destination: WhatsAppDestination, from: string, whatsAppCallOptions?: WhatsAppCallOptions): WhatsAppCall`](#call-whatsapp)
- [`getAudioInputDevices(): Promise<MediaDeviceInfo[]>`](#get-audio-input-devices)
- [`getAudioOutputDevices(): Promise<MediaDeviceInfo[]>`](#get-audio-output-devices)
- [`getVideoInputDevices(): Promise<MediaDeviceInfo[]>`](#get-video-input-devices)
- [`setAudioInputDevice(deviceId: string)`](#set-audio-input-device)
- [`setVideoInputDevice(deviceId: string)`](#set-video-input-device)
- [`unsetAudioInputDevice(deviceId: string)`](#unset-audio-input-device)
- [`unsetVideoInputDevice(deviceId: string)`](#unset-video-input-device)

### Rooms

- [`joinRoom(roomName: string, options?: RoomCallOptions): RoomCall`](#join-room)

### Event handlers

There are two types of events in Infobip RTC API:

- [`RTC events`](#on) - Ones that are configured globally, per connection basis. Allowed values are: `connected`,
  `disconnected`, `reconnecting`, `reconnected`, `incoming-application-call`, and `incoming-webrtc-call`.
- [`Calls API events`](./CallsApiEvent) - Ones that are configured per call basis. Allowed values are: `ringing`, `early-media`, `established`, `hangup`,
  `error`, `camera-video-added`, `camera-video-updated`, `camera-video-removed`, `screen-share-added`, `screen-share-removed`, `room-joined`, `room-left`,
  `conference-joined`, `conference-left`, `participant-joining`, `participant-joined`, `participant-muted`, `participant-unmuted`, `participant-deaf`,
  `participant-undeaf`, `participant-started-talking`, `participant-stopped-talking`, `participant-left`, `participant-camera-video-added`,
  `participant-camera-video-removed`, `participant-screen-share-added`, `participant-screen-share-removed`, `reconnecting`, `reconnected`,
  `participant-disconnected`,`participant-reconnected`, `remote-disconnected`, `remote-reconnected`, `remote-muted`, `remote-unmuted`,
  `remote-camera-video-added`, `remote-camera-video-removed`, `remote-screen-share-added`, `remote-screen-share-removed`, `network-quality-changed`,
  `remote-network-quality-changed`, `call-recording-started`, `call-recording-stopped`, `conference-recording-started`, `conference-recording-stopped`,
  `dialog-recording-started`, `dialog-recording-stopped`, `room-recording-started`, `role-changed`, `participant-role-changed`, `talking-while-muted`,
  `started-talking`, `stopped-talking`, `message-received`.

For details about which type of call can receive which types of events, please consult their respective reference
documentation.

\
\
<a id="connect"></a>

## `connect()`

### Description

Connects to Infobip's WebSocket API (WebRTC platform), using authentication and options supplied through the
constructor. If any temporary errors occur (e.g. network issue), the connection will be reattempted with an exponential
backoff with an initial delay of 50 ms, up to 1000 ms, over 50 attempts. In case the retries fail, or a permanent error
occurs (e.g. authentication error), an error is thrown. Also throws in case the status isn't `OFFLINE`.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
```

\
\
<a id="disconnect"></a>

## `disconnect()`

### Description

Disconnects from Infobip's WebSocket API (WebRTC platform), if connected. Throws an error if status is not `ONLINE`.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
infobipRTC.disconnect();
```

\
\
<a id="connected-user"></a>

## `connectedUser()`

### Description

Returns information about the currently connected user.

### Arguments

- `none`

### Returns

- [`User`](./User) - Instance of the `User` object

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let user = infobipRTC.connectedUser();
```

\
\
<a id="on"></a>

## `on(eventName, eventHandler)`

### Description

Configures the event handler for RTC events, ones that are configured globally, per connection basis.

### Arguments

- `eventName`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Name of the RTC event. Allowed values are:
  `connected`, `disconnected`, `reconnecting`, `reconnected`, `incoming-application-call` and `incoming-webrtc-call`.
- `eventHandler`: `any` - Function that will be called when specified event occurs, with exactly one parameter being
  passed to the function containing event information. Depending on the event, the passed parameter will contain a set
  of fields that will describe the event, namely:

    - `connected` - `identity` field (identity set by Infobip client's app, when generating token via Infobip's
      [HTTP /webrtc/1/token](https://www.infobip.com/docs/api#channels/webrtc/generate-webrtc-token) endpoint) will be
      provided.

      ```javascript
      event = { identity: 'alice' }
      ```

    - `disconnected` - `reason` field will be provided, describing the reason why Infobip's WebSocket got disconnected.

      ```javascript
      event = { reason: 'Connection error.' }
      ```

    - `reconnecting` - No additional fields will be passed.

      ```javascript
      event = {}
      ```

    - `reconnected` - No additional fields will be passed.

      ```javascript
      event = {}
      ```

    - `incoming-application-call` - Incoming application call event (instance
      of [`IncomingApplicationCallEvent`](./IncomingApplicationCallEvent) class), containing incoming application call (
      instance of [`IncomingApplicationCall`](./IncomingApplicationCall) class) and custom data, will be provided.

      ```javascript
      event = { incomingCall: IncomingApplicationCall, customData: CustomData }
      ```

    - `incoming-webrtc-call` - Incoming WebRTC call event (instance
      of [`IncomingWebrtcCallEvent`](./IncomingWebrtcCallEvent) class), containing incoming WebRTC call (instance
      of [`IncomingWebrtcCall`](./IncomingWebrtcCall) class) and custom data, will be provided.

      ```javascript
      event = { incomingCall: IncomingWebrtcCall, customData: CustomData }
      ```

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
infobipRTC.on('connected', function (event) {
    console.log(`Connected with identity: ${event.identity}`);
});

infobipRTC.on('incoming-webrtc-call', function (event) {
    console.log(`Incoming call from: ${event.incomingCall.source().identifier}`);
});
```

\
\
<a id="remove-listener"></a>

## `removeListener(eventName, eventHandler)`

### Description

Removes a previously registered RTC event handler. Pass the exact same handler function reference that was used with
[`on(...)`](#on).

### Arguments

- `eventName`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Name of the RTC event. Allowed values are:
  `connected`, `disconnected`, `reconnecting`, `reconnected`, `incoming-application-call` and `incoming-webrtc-call`.
- `eventHandler`: `any` - The same function reference that was previously registered with [`on(...)`](#on).

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-da44556dab5', {debug: true});
infobipRTC.connect();

const onConnected = (event) => {
    console.log(`Connected with identity: ${event.identity}`);
};

infobipRTC.on('connected', onConnected);

// later
infobipRTC.removeListener('connected', onConnected);
```

\
\
<a id="call-application"></a>

## `callApplication(callsConfigurationId, options)`

### Description

Makes an outgoing application call through Infobip's Calls platform to your application.

### Arguments

- `callsConfigurationId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Represents the `Calls Configuration ID`, which is configured using
  the [`Calls Configuration API`](https://www.infobip.com/docs/api/channels/voice/calls/calls-configurations).
- `options`: [`ApplicationCallOptions`](./ApplicationCallOptions) - Optional additional options used to configure an
  application call.

### Returns

- [`ApplicationCall`](./ApplicationCall) - Instance of the `ApplicationCall`.

### Examples

- Example of initiating audio call:

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().setAudio(true).build());
```

- Example of initiating video call:

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let applicationCall = infobipRTC.callApplication('45g2gql9ay4a2blu55uk1628', ApplicationCallOptions.builder().setVideo(true).build());
```

- Example of initiating a call towards Infobip Conversations:

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let applicationCall = infobipRTC.callApplication(InfobipCallsConfiguration.CONVERSATIONS, ApplicationCallOptions.builder().setAudio(true).build());
```

\
\
<a id="call-webrtc"></a>

## `callWebrtc(identity, options)`

### Description

Makes an outgoing WebRTC call through Infobip's Calls platform to another WebRTC identity.

### Arguments

- `identity`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Destination identity to call. If the identity does not exist, the call will be hung up with the proper reason.
- `options`: [`WebrtcCallOptions`](./WebrtcCallOptions) - Optional additional options used to configure a WebRTC
  applications call.

### Returns

- [`WebrtcCall`](./WebrtcCall) - Instance of the `WebrtcCall`.

### Examples

- Example of initiating audio call:

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let webrtcCall = infobipRTC.callWebrtc('Alice');
```

- Example of initiating video call:

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let webrtcCall = infobipRTC.callWebrtc('Bob', WebrtcCallOptions.builder().setVideo(true).build());
```

\
\
<a id="call-phone"></a>

## `callPhone(phoneNumber, phoneCallOptions)`

### Description

Makes an outgoing call to a given phone number (physical device, connected to Public Switched Telephone Network, mobile
or landline).

### Arguments

- `phoneNumber`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Destination phone number to call. If the phone number does not exist, the call will be hung up with the proper reason.
- `phoneCallOptions`: [`PhoneCallOptions`](./PhoneCallOptions) - Optional additional options used to configure the
  phone call.

### Returns

- [`PhoneCall`](./PhoneCall) - Instance of the `PhoneCall`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let phoneCall = infobipRTC.callPhone('41793026727', PhoneCallOptions.builder().setFrom('33712345678').build());
```

\
\
<a id="call-viber"></a>

## `callViber(phoneNumber, from, viberCallOptions)`

### Description

Makes an outgoing call to a Viber application associated with the given phone number.

### Arguments

- `phoneNumber`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Destination phone number to call. If the phone number does not exist, the call will be hung up with the proper reason.
- `from`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - The
  field indicating what phone number should be used when making the call.
- `viberCallOptions`: [`ViberCallOptions`](./ViberCallOptions) - Optional additional options used to configure a viber
  call.

### Returns

- [`ViberCall`](./ViberCall) - Instance of the `ViberCall`.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let viberCall = infobipRTC.callViber('41793026727', '33712345678', ViberCallOptions.builder().build());
```

\
\
<a id="call-whatsapp"></a>

## `callWhatsApp(destination, from, whatsAppCallOptions)`

### Description

Makes an outgoing call to a WhatsApp user identified either by a phone number or by a WhatsApp Business-Scoped User ID
(BSUID). Throws an error if the destination contains neither `phoneNumber` nor `bsuid`, or if any of the provided values
or `from` is in an invalid format.

### Arguments

- `destination`: [`WhatsAppDestination`](./WhatsAppDestination) - Destination to call. Must contain either `phoneNumber`
  or `bsuid`.
- `from`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - The
  field indicating what phone number should be used when making the call. May contain only digits, with an optional
  leading `+`.
- `whatsAppCallOptions`: [`WhatsAppCallOptions`](./WhatsAppCallOptions) - Optional additional options used to configure
  a WhatsApp call.

### Returns

- [`WhatsAppCall`](./WhatsAppCall) - Instance of the `WhatsAppCall`.

### Examples

- Example of calling a WhatsApp user by phone number:

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let whatsAppCall = infobipRTC.callWhatsApp({phoneNumber: '41793026727'}, '33712345678', WhatsAppCallOptions.builder().build());
```

- Example of calling a WhatsApp user by BSUID:

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let whatsAppCall = infobipRTC.callWhatsApp({bsuid: 'US.13491208655302741918'}, '33712345678');
```

\
\
<a id="join-room"></a>

## `joinRoom(roomName, options)`

### Description

Joins a room call on Infobip's WebRTC platform.

### Arguments

- `roomName`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name
  of the room to join.
- `options`: [`RoomCallOptions`](./RoomCallOptions) - Optional additional options used to configure a room call.

### Returns

- [`RoomCall`](./RoomCall) - Instance of the `RoomCall`.

### Examples

- Example of initiating an audio room call:

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().build());
```

- Example of initiating a video room call:

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setVideo(true).build());
```

\
\
<a id="get-audio-input-devices"></a>

## `getAudioInputDevices()`

### Description

Returns available audio input devices.

### Arguments

- `none`

### Returns

- [`Promise<MediaDeviceInfo[]>`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDeviceInfo) - Promise that
  resolves to an array containing available audio input devices info.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
infobipRTC.getAudioInputDevices()
    .then(devices => {
        devices.forEach(device => console.log(device.label));
    })
    .catch(error => console.error(`Error: ${error.message}`));
```

\
\
<a id="get-audio-output-devices"></a>

## `getAudioOutputDevices()`

### Description

Returns available audio output devices.

### Arguments

- `none`

### Returns

- [`Promise<MediaDeviceInfo[]>`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDeviceInfo) - Promise that
  resolves to an array containing available audio output devices info.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
infobipRTC.getAudioOutputDevices()
    .then(devices => {
        devices.forEach(device => console.log(device.label));
    })
    .catch(error => console.error(`Error: ${error.message}`));
```

\
\
<a id="get-video-input-devices"></a>

## `getVideoInputDevices()`

### Description

Returns available video input devices.

### Arguments

- `none`

### Returns

- [`Promise<MediaDeviceInfo[]>`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDeviceInfo) - Promise that
  resolves to an array containing available video input devices info.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
infobipRTC.getVideoInputDevices()
    .then(devices => {
        devices.forEach(device => console.log(device.label));
    })
    .catch(error => console.error(`Error: ${error.message}`));
```

\
\
<a id="set-audio-input-device"></a>

## `setAudioInputDevice(deviceId)`

### Description

Sets the audio input device with the given id as the default option for all subsequent calls.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Audio input device identifier.

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
infobipRTC.setAudioInputDevice('audioDeviceId');
```

\
\
<a id="set-video-input-device"></a>

## `setVideoInputDevice(deviceId)`

### Description

Sets the video input device with the given id as the default option for all subsequent calls.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Video input device identifier.

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
infobipRTC.setVideoInputDevice('videoDeviceId');
```

\
\
<a id="unset-audio-input-device"></a>

## `unsetAudioInputDevice(deviceId)`

### Description

Clears the specified audio input device as the default device. Instead, the system default will be used for subsequent
calls.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Audio input device identifier.

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
infobipRTC.unsetAudioInputDevice('audioDeviceId');
```

\
\
<a id="unset-video-input-device"></a>

## `unsetVideoInputDevice(deviceId)`

### Description

Clears the specified video input device as the default device. Instead, the system default will be used for subsequent
calls.

### Arguments

- `deviceId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Video input device identifier.

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();
infobipRTC.unsetVideoInputDevice('videoDeviceId');
```
