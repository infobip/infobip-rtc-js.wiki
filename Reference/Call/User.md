- [`constructor(private _identity: string, private _displayName: string)`](#constructor)
- [`identity(): string`](#identity)
- [`displayName(): string`](#display-name)
\
\
<a name="constructor"></a>

## `constructor(identity, displayName)`

### Description

Creates a new instance using given parameters.

### Arguments

- `identity`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Representing identity of the registered User.
- `displayName`: [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) -
  Representing what should be displayed on the device at call receiving end.

### Returns

- [`User`](./User) - Created instance.

### Example

```javascript
let identity = obtainIdentity();
let displayName = obtainDisplayName();

let registeredUser = new User(identity, displayName);
console.log(`User with identity: ${registeredUser.identity()} and displayName: ${registeredUser.displayName()}`);
```

\
\
<a name="identity"></a>

## `identity(): string`

### Description

Getter for `identity` field.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Value
  of `identity` field.

### Example

```javascript
let identity = obtainIdentity();
let displayName = obtainDisplayName();

let registeredUser = new User(identity, displayName);
console.log(`User with identity: ${registeredUser.identity()}`);
```

\
\
<a name="display-name"></a>

## `displayName(): string`

### Description

Getter for `displayName` field.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Value
  of `displayName` field.

### Example

```javascript
let identity = obtainIdentity();
let displayName = obtainDisplayName();

let registeredUser = new User(identity, displayName);
console.log(`User with displayName: ${registeredUser.displayName()}`);
```
