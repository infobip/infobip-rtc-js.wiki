* [`constructor(private _identity: string, private _displayName: string)`](#constructor)
* [`identity()`](#identity)
* [`displayName()`](#displayName)
\
\
<a name="constructor"></a>
## `constructor(identity, displayName)`

### Description
Creates a new instance using given parameters.

### Arguments
* `identity`: *string* - Representing identity of the registered User.
* `displayName`: *string* - Representing what should be displayed on the device at call receiving end.

### Returns
[`User`](./User) - Created instance.

### Example
```
let identity = obtainIdentity();
let displayName = obtainDisplayName();

let registeredUser = new User(identity, displayName);
console.log('User with identity: %s and displayName: %s', registeredUser.identity, registeredUser.displayName);
```
\
\
<a name="identity"></a>
## `identity()`

### Description
Getter for `identity` field.

### Arguments
none

### Returns
`String` - Value of `identity` field.

### Example
```
String identity = obtainIdentity();
String displayName = obtainDisplayName();

User registeredUser = new User(identity, displayName);
console.log('User with identity: %s', registeredUser.identity);
```
\
\
<a name="displayName"></a>
## `displayName()`

### Description
Getter for `displayName` field.

### Arguments
none

### Returns
`String` - Value of `displayName` field.

### Example
```
String identity = obtainIdentity();
String displayName = obtainDisplayName();

User registeredUser = new User(identity, displayName);
console.log('User with displayName: %s', registeredUser.displayName);
```