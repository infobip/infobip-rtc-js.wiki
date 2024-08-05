- [`static builder(): PlatformBuilder`](#builder)
- [`applicationId(): string`](#application-id)
- [`entityId(): string`](#entity-id)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `PlatformOptions`.

### Arguments

- `none`

### Returns

- [`PlatformOptionsBuilder`](./PlatformOptionsBuilder) - Instance of the builder.

### Example

```javascript
let platformOptionsBuilder = PlatformOptions.builder();
```

\
\
<a name="application-id"></a>

## `applicationId()`

### Description

Getter for the `applicationId` field.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Value of
  the `applicationId` field representing the identifier of the application that the call should be associated with.

### Example

```javascript
let platformOptions = PlatformOptions.builder().setApplicationId("my-application-id").build();
let applicationId = platformOptions.applicationId;
```

\
\
<a name="entity-id"></a>

## `entityId()`

### Description

Getter for the `entityId` field.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Value of
  the `entityId` field representing the identifier of the entity that the call should be associated with.

### Example

```javascript
let platformOptions = PlatformOptions.builder().setEntityId("my-entity-id").build();
let entityId = platformOptions.entityId;
```
