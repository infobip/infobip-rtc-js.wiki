- [`setApplicationId(_applicationId: string): PlatformOptionsBuilder`](#set-application-id)
- [`setEntityId(_entityId: string): PlatformOptionsBuilder`](#set-entity-id)
- [`build(): PlatformOptions`](#build)

\
\
<a name="set-application-id"></a>

## `setApplicationId(applicationId)`

### Description

Setter for the `applicationId` field.

### Arguments

- `applicationId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Value representing the identifier of the application that the call should be associated 
  with.

### Returns

- [`PlatformOptionsBuilder`](./PlatformOptionsBuilder) - Instance of the builder.

### Example

```javascript
let platformOptionsBuilder = PlatformOptions.builder();
platformOptionsBuilder.setApplicationId("my-application-id");
```

\
\
<a name="set-entity-id"></a>

## `setEntityId(entityId)`

### Description

Setter for the `entityId` field.

### Arguments

- `entityId`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Value representing the identifier of the entity that the call should be associated
  with.

### Returns

- [`PlatformOptionsBuilder`](./PlatformOptionsBuilder) - Instance of the builder.

### Example

```javascript
let platformOptionsBuilder = PlatformOptions.builder();
platformOptionsBuilder.setEntityId("my-entity-id");
```

\
\
<a name="build"></a>

## `build()`

### Description

Builds a new instance of the `PlatformOptions`.

### Arguments

- `none`

### Returns

- [`PlatformOptions`](./PlatformOptions) - Instance of the `PlatformOptions`.

### Example

```javascript
let platformOptionsBuilder = PlatformOptions.builder();
let platformOptions = platformOptionsBuilder.build();
```
