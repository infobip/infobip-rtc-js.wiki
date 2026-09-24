- [`send(text: string, to?: Endpoint): Promise<string>`](#send)
- [`on(event: DataChannelEvent, handler: DataChannelEventHandlers): void`](#on-datachannel)
- [`removeListener(event: DataChannelEvent, handler: DataChannelEventHandlers): void`](#remove-listener-datachannel)

\
\
<a id="send"></a>

## `send(text, to)`

### Description

Sends text to a specific endpoint in the call.

### Arguments

- [`text`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - The data to be
  sent through the data channel.
- [`to`](./Endpoint) - Optional [`Endpoint`](./Endpoint) that should receive the text. If not specified, text is
  broadcast to all endpoints in the data channel.

### Returns

- [`Promise<string>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) -
  Promise that resolves
  to [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) which
  represents the message ID.

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();

let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setDataChannel(true).build());
roomCall.dataChannel()
    .send('Hello world!')
    .then(id => console.log(`Sent text with id: ${id}`));
```

\
\
<a id="on-datachannel"></a>

## `on(event, handler)`

### Description

Configures the event handler for data channel events.

### Arguments

- `event`: [`DataChannelEvent`](./DataChannelEvent) - Name of the data channel event. Allowed values are a subset
  of [`DataChannelEvent`](./DataChannelEvent).
- `handler`: `DataChannelEventHandlers` - Function that will be called when specified event occurs, with exactly one
  parameter being passed to the function containing event information. Depending on the event, the passed parameter will
  contain a set of fields that will describe the event, namely:

    - [`TEXT_DELIVERED_EVENT`](./DataChannelEvent#text-delivered) - The data received in this event includes: the ID
      associated with the text, the date, and a boolean representing whether the text was delivered successfully or not.

        ```javascript
        event = { id: string, date: Date, delivered: boolean }
        ```

    - [`TEXT_RECEIVED_EVENT`](./DataChannelEvent#text-received) - The data received in this event includes: the text,
      the [`Endpoint`](./Endpoint) representing the sender, a boolean which represents whether the text is sent directly
      to its recipient or not, and the date.

        ```javascript
        event = { text: string, from: Endpoint, isDirect: boolean, date: Date }
        ```

    - [`BROADCAST_TEXT_RECEIVED_EVENT`](./DataChannelEvent#broadcast-text-received) - The data received in this event
      includes: the text and the date.

        ```javascript
        event = { text: string, date: Date }
        ```

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();

let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setDataChannel(true).build());
let dataChannel = roomCall.dataChannel();

dataChannel.on(DataChannelEvent.TEXT_DELIVERED_EVENT, (event) => {
    let delivered = event.delivered ? 'delivered' : 'not delivered';
    console.log(`Text with id ${event.id} was ${delivered}.`);
})

dataChannel.on(DataChannelEvent.TEXT_RECEIVED_EVENT, (event) => {
    console.log(`Received text ${event.text} from ${event.from.identifier}.`)
});

dataChannel.on(DataChannelEvent.BROADCAST_TEXT_RECEIVED_EVENT, (event) => {
    console.log(`Received broadcast: ${event.text}`)
})
```

\
\
<a id="remove-listener-datachannel"></a>

## `removeListener(event, handler)`

### Description

Removes a previously registered data channel event handler. Pass the exact same handler function reference that was used with [`on(...)`](#on-datachannel).

### Arguments

- `event`: [`DataChannelEvent`](./DataChannelEvent) - Name of the data channel event.
- `handler`: `DataChannelEventHandlers` - The same function reference that was previously registered with [`on(...)`](#on-datachannel).

### Returns

- `N/A`

### Example

```javascript
let infobipRTC = createInfobipRtc('2e29c3a0-730a-4526-93ce-cda44556dab5', {debug: true});
infobipRTC.connect();

let roomCall = infobipRTC.joinRoom('test_room', RoomCallOptions.builder().setDataChannel(true).build());
let dataChannel = roomCall.dataChannel();

const handleTextReceived = (event) => {
    console.log(`Received text ${event.text} from ${event.from.identifier}.`);
};

dataChannel.on(DataChannelEvent.TEXT_RECEIVED_EVENT, handleTextReceived);

// later
dataChannel.removeListener(DataChannelEvent.TEXT_RECEIVED_EVENT, handleTextReceived);