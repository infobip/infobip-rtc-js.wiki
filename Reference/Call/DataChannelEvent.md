- [`TEXT_DELIVERED_EVENT`](#text-delivered)
- [`TEXT_RECEIVED_EVENT`](#text-received)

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
