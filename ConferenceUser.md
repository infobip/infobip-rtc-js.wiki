* [`identity`](#identity)
* [`displayName`](#displayName)
* [`muted`](#muted)
* [`talking`](#talking)
\
\
<a name="identity"></a>
## `identity`

### Description
Getter for `identity` field. Represents unique identifier of WebRTC subscriber.

### Arguments
none

### Returns
`string` - Value of `identity` field.

### Example
```
let conferenceUser = event.user;
console.log('User with identity: %s', conferenceUser.identity);
```
\
\
<a name="displayName"></a>
## `displayName`

### Description
Getter for `displayName` field. Represents user-friendly name of WebRTC subscriber.

### Arguments
none

### Returns
`string` - Value of `displayName` field.

### Example
```
let conferenceUser = event.user;
console.log('User with displayName: %s', conferenceUser.displayName);
```
\
\
<a name="muted"></a>
## `muted`

### Description
Getter for `muted` field.

### Arguments
none

### Returns
`boolean` - Value of `muted` field. True if user's audio is muted, false otherwise.

### Example
```
let conferenceUser = event.user;
console.log('User is muted: %s', conferenceUser.muted);
```
\
\
<a name="talking"></a>
## `talking`

### Description
Getter for `talking` field. True if user is talking, otherwise false.

### Arguments
none

### Returns
`boolean` - Value of `talking` field.

### Example
```
let conferenceUser = event.user;
console.log('User with talking: %s', conferenceUser.talking);
```