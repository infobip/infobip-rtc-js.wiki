- [`setDeclineOnAllDevices(_declineOnAllDevices: boolean): DeclineOptionsBuilder`](#set-decline-on-all-devices)
- [`build(): DeclineOptions`](#build)

\
\
<a name="set-decline-on-all-devices"></a>

## `setDeclineOnAllDevices(declineOnAllDevices)`

### Description

Setter for the `declineOnAllDevices` field.

### Arguments

- `declineOnAllDevices`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
`false` by default, meaning this call will only be rejected on the current device, while other devices receiving this call won't be affected and may still receive the call.

### Returns

- [`DeclineOptionsBuilder`](./DeclineOptionsBuilder) - Instance of the builder.

### Example

```javascript
let declineOptionsBuilder = DeclineOptions.builder();
declineOptionsBuilder.setDeclineOnAllDevices(true);
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `DeclineOptions`.

### Arguments

- `none`

### Returns

- [`DeclineOptions`](./DeclineOptions) - Instance of the `DeclineOptions`.

### Example

```javascript
let declineOptionsBuilder = DeclineOptions.builder();
let declineOptions = declineOptionsBuilder.build();
```
