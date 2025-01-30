- [`static builder(): DeclineOptionsBuilder`](#builder)
- [`declineOnAllDevices(): boolean`](#decline-on-all-devices)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `DeclineOptions`.

### Arguments

- `none`

### Returns

- [`DeclineOptionsBuilder`](./DeclineOptionsBuilder) - Instance of the builder.

### Example

```javascript
let declineOptionsBuilder = DeclineOptions.builder();
let declineOptions = declineOptionsBuilder.build();
```

\
\
<a name="decline-on-all-devices"></a>

## `declineOnAllDevices()`

### Description

Getter for the `declineOnAllDevices` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  Value of the `declineOnAllDevices` field. `true` if the incoming call should be declined on all devices, otherwise `false`.

### Example

```javascript
let declineOptions = DeclineOptions.builder().setDeclineOnAllDevices(true).build();
console.log(`Incoming call will be declined on all devices: ${declineOptions.declineOnAllDevices()}`);
```
