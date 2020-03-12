* [`constructor(private _identity: string, private _displayName: string)`](#constructor)
* [`identity()`](#identity)
* [`displayName()`](#displayName)

<a name="constructor"></a>
## `constructor(identity, displayName)`

### Description
Creates new instance using given parameters.

### Arguments
* `identity`: *string* - Representing identity of the registered User.
* `displayName`: *string* - Representing what should be displayed on device at call receiving end.

### Returns
[`User`](./User.md) - Created instance.

### Example
```
let identity = obtainIdentity();
let displayName = obtainDisplayName();

let registeredUser = new User(identity, displayName);
Log.d("WebRTC", "User with identity: " + registeredUser.identity + " and displayName: " + registeredUser.displayName);
```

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
Log.d("WebRTC", "User with identity: " + registeredUser.identity);
```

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
Log.d("WebRTC", "User with displayName: " + registeredUser.displayName);
```