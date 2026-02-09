- [`setEnabled(enabled: boolean): MachineDetectionOptionsBuilder`](#set-enabled)
- [`setDetectionTime(detectionTime: number): MachineDetectionOptionsBuilder`](#set-detection-time)
- [`build(): MachineDetectionOptions`](#build)

\
\
<a name="set-enabled"></a>

## `setEnabled(enabled)`

### Description

Setter for the `enabled` field.

### Arguments

- `enabled`: [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
  `true` if machine detection should be enabled for the call. Disabled by default.

### Returns

- [`MachineDetectionOptionsBuilder`](./MachineDetectionOptionsBuilder) - Instance of the builder.

### Example

```javascript
let machineDetectionOptionsBuilder = MachineDetectionOptions.builder();
machineDetectionOptionsBuilder.setEnabled(true);
```

\
\
<a name="set-detection-time"></a>

## `setDetectionTime(detectionTime)`

### Description

Setter for the `detectionTime` field.

### Arguments

- `detectionTime`: [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) -
  Duration in seconds for which machine detection will run. Default value is `3.7` seconds. Shorter detection times
  (as little as 1 second) help identify voicemail pickup quickly, while longer detection times (up to 5 seconds)
  improve the accuracy of distinguishing between humans and machines.

### Returns

- [`MachineDetectionOptionsBuilder`](./MachineDetectionOptionsBuilder) - Instance of the builder.

### Example

```javascript
let machineDetectionOptionsBuilder = MachineDetectionOptions.builder();
machineDetectionOptionsBuilder.setDetectionTime(5);
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `MachineDetectionOptions`.

### Arguments

- `none`

### Returns

- [`MachineDetectionOptions`](./MachineDetectionOptions) - Instance of the `MachineDetectionOptions`.

### Example

```javascript
let machineDetectionOptionsBuilder = MachineDetectionOptions.builder();
let machineDetectionOptions = machineDetectionOptionsBuilder.setEnabled(true).setDetectionTime(5).build();
```
