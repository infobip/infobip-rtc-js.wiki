# `extends` [`CallOptions`](./CallOptions)

- [`static builder(): PhoneCallOptionsBuilder`](#builder)
- [`from(): string`](#from)
- [`machineDetectionOptions(): MachineDetectionOptions`](#machine-detection-options)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of the `PhoneCallOptions`.

### Arguments

- `none`

### Returns

- [`PhoneCallOptionsBuilder`](./PhoneCallOptionsBuilder) - Instance of the builder.

### Example

```javascript
let phoneCallOptionsBuilder = PhoneCallOptions.builder();
```

\
\
<a name="from"></a>

## `from()`

### Description

Getter for the `from` field.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Value of
  the `from` field indicating what phone number should be used when making the call.

### Example

```javascript
let phoneCallOptions = PhoneCallOptions.builder().setFrom('33712345678').build();
let from = phoneCallOptions.from;
```

\
\
<a name="machine-detection-options"></a>

## `machineDetectionOptions()`

### Description

Getter for the `machineDetectionOptions` field.

### Arguments

- `none`

### Returns

- [`MachineDetectionOptions`](./MachineDetectionOptions) - Value of the `machineDetectionOptions` field containing
  configuration for machine detection during the call.

### Example

```javascript
let machineDetectionOptions = MachineDetectionOptions.builder().setEnabled(true).build();
let phoneCallOptions = PhoneCallOptions.builder().setMachineDetectionOptions(machineDetectionOptions).build();
let options = phoneCallOptions.machineDetectionOptions;
```
