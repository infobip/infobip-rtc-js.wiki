# `extends` [`Call`](./Call)

* [`String destination()`](#destination)

<a name="destination"></a>
## `destination()`

### Description
Returns destination User which was called.

### Arguments
none

### Returns
[`User`](./User) - Destination to which call was placed.

### Example
```
let infobipRTC = new InfobipRTC('2e29c3a0-730a-4526-93ce-cda44556dab5', {url: 'portunus.infobip.com'});
let outgoingCall = infobipRTC.call('Alice');
console.log('Calling ' + outgoingCall.destination().identity() + ' ' + outgoingCall.destination().displayName());
```