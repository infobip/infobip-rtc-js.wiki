- [`TEXT_DELIVERED_EVENT`](#text-delivered)
- [`TEXT_RECEIVED_EVENT`](#text-received)
- [`BROADCAST_TEXT_RECEIVED_EVENT`](#broadcast-text-received)

\
\
<a name="text-delivered"></a>

## `TEXT_DELIVERED_EVENT`

### Description

Event triggered when a text has been (un)successfully delivered.

### Payload

```javascript
event = { id: string, date: Date, delivered: boolean }
```

\
\
<a name="text-received"></a>

## `TEXT_RECEIVED_EVENT`

### Description

Event triggered when a text has been received.

### Payload

```javascript
event = { text: string, from: Endpoint, isDirect: boolean, date: Date }
```

\
\
<a name="broadcast-text-received"></a>

## `BROADCAST_TEXT_RECEIVED_EVENT`

### Description

Event triggered when a broadcast has been received. A broadcast is a message that is
sent to all conference or dialog participants with an open [`DataChannel`](./DataChannel) by invoking
Calls API methods for [conferences](https://www.infobip.com/docs/api/channels/voice/calls/conference-calls/conference-broadcast-webrtc-text) 
and [dialogs](https://www.infobip.com/docs/api/channels/voice/calls/dialog-calls/dialog-broadcast-webrtc-text) respectively.

> **_Note: This event and its associated Calls API endpoints are deprecated. Please migrate to using the [`MESSAGE_RECEIVD`](./CallsApiEvent#message-received)
event instead._**

### Payload

```javascript
event = { text: string, date: Date }
```
