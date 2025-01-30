- [`identity(): string`](#identity)
- [`displayName(): string`](#display-name)

\
\
<a name="identity"></a>

## `identity()`

### Description

Returns the identity of the user.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)

### Example

```javascript
let currentUser = new User('someIdentity', 'someDisplayName');
let currentUserIdentity = currentUser.identity;
```

\
\
<a name="display-name"></a>

## `displayName()`

### Description

Returns the display name of the user.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)

### Example

```javascript
let currentUser = new User('someIdentity', 'someDisplayName');
let displayName = currentUser.displayName;
```
