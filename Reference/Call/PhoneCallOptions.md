# `extends` [`CallOptions`](./CallOptions)

- [`static builder(): PhoneCallOptionsBuilder`](#builder)
- [`from(): string`](#from)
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
let phoneCallOptions = phoneCallOptionsBuilder.build();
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
console.log(`Call from number ${phoneCallOptions.from}`);
```
