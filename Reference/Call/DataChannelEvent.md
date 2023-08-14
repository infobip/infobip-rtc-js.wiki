- [`DELIVERED_TEXT_EVENT`](#delivered-text)
- [`RECEIVED_TEXT_EVENT`](#received-text)

\
\
<a name="delivered-text"></a>

## `DELIVERED_TEXT_EVENT`

### Description

Event triggered when a text has been (un)successfully delivered.

### Payload

```javascript
event = { id: string, date: Date, delivered: boolean }
```

\
\
<a name="received-text"></a>

## `RECEIVED_TEXT_EVENT`

### Description

Event triggered when a text has been received.

### Payload

```javascript
event = { text: string, from: Endpoint, isDirect: boolean, date: Date }
```
