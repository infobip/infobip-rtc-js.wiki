- [`static builder(): MachineDetectionOptionsBuilder`](#builder)
- [`enabled(): boolean`](#enabled)
- [`detectionTime(): number`](#detection-time)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of the `MachineDetectionOptions`.

### Arguments

- `none`

### Returns

- [`MachineDetectionOptionsBuilder`](./MachineDetectionOptionsBuilder) - Instance of the builder.

### Example

```javascript
let machineDetectionOptionsBuilder = MachineDetectionOptions.builder();
```

\
\
<a name="enabled"></a>

## `enabled()`

### Description

Getter for the `enabled` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Value of
  the `enabled` field indicating whether machine detection is enabled for the call.

### Example

```javascript
let machineDetectionOptions = MachineDetectionOptions.builder().setEnabled(true).build();
let enabled = machineDetectionOptions.enabled;
```

\
\
<a name="detection-time"></a>

## `detectionTime()`

### Description

Getter for the `detectionTime` field.

### Arguments

- `none`

### Returns

- [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Value of
  the `detectionTime` field indicating the duration in seconds for which machine detection will run.

### Example

```javascript
let machineDetectionOptions = MachineDetectionOptions.builder().setEnabled(true).setDetectionTime(5).build();
let detectionTime = machineDetectionOptions.detectionTime;
```
