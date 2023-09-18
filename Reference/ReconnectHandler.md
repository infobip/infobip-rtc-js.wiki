```
type ReconnectHandler = (reconnectingCallId: string, reconnectingCallOptions: ApplicationCallOptions) => ApplicationCallOptions;
```

A function used to prepare the [`ApplicationCallOptions`](./ApplicationCallOptions) used for the reconnected call.

The parameter `reconnectingCallId` represents the id of the old (reconnecting) call, while the `reconnectingCallOptions`
are the [`ApplicationCallOptions`](./ApplicationCallOptions) representing the state the call was in when
the reconnecting process started. The returned [`ApplicationCallOptions`](./ApplicationCallOptions) are the options
to be used in the new (reconnected) call.

Generally, you can use this to add some custom data necessary for handling the flow of the reconnected call on your
backend application, but you can also change other options (such as audio or video).

For example, you might add the `reconnectingCallId` to the custom data, which you can use on your backend application
to check whether the old (reconnecting) call is still in conference, and kick it before connecting with the new 
(reconnected) call.

Another potential use case could be explicitly turning video off through the returned options.
