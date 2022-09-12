- [`identity`](#identity)
- [`displayName`](#display-name)
- [`muted`](#muted)
- [`talking`](#talking)
\
\
<a name="identity"></a>

## `identity`

### Description

Getter for `identity` field. Represents unique identifier of WebRTC subscriber.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Value
  of `identity` field.

### Example

```javascript
let conferenceUser = event.user;
console.log(`User with identity: ${conferenceUser.identity}`);
```

\
\
<a name="display-name"></a>

## `displayName`

### Description

Getter for `displayName` field. Represents user-friendly name of WebRTC subscriber.

### Arguments

- `none`

### Returns

- [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Value
  of `displayName` field.

### Example

```javascript
let conferenceUser = event.user;
console.log(`User with displayName: ${conferenceUser.displayName}`);
```

\
\
<a name="muted"></a>

## `muted`

### Description

Getter for `muted` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
Value of `muted` field. True if user's audio is muted, false otherwise.

### Example

```javascript
let conferenceUser = event.user;
console.log(`User is muted: ${conferenceUser.muted}`);
```

\
\
<a name="talking"></a>

## `talking`

### Description

Getter for `talking` field. True if user is talking, otherwise false.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) -
Value of `talking` field.

### Example

```javascript
let conferenceUser = event.user;
console.log(`User is talking: ${conferenceUser.talking}`);
```
