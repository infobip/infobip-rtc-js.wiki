* [`id`](#id)
* [`name`](#name)
* [`description`](#description)
\
\
<a name="id"></a>
## `id`: *int*
Status ID, every status has it's unique identifier.
\
\
<a name="name"></a>
## `name`: *string*
Status name. Name conforms to the programming language's enum notation.
\
\
<a name="description"></a>
## `description`: *string*
Status description. Sentence that tells exactly what caused hangup.

## Possible Values
<table>
    <thead>
        <th>ID</th>
        <th>Name</th>
        <th>Description</th>
        <th>Note</th>
    </thead>
    <tbody>
        <tr>
            <td>0</td>
            <td>NO_ERROR</td>
            <td>No Error.</td>
            <td></td>
        </tr>
        <tr>
            <td>5701</td>
            <td>EC_CALL_ANSWERED_ON_ANOTHER_DEVICE</td>
            <td>See note.</td>
            <td>Call answered on another device.</td>
        </tr>
        <tr>
            <td>5800</td>
            <td>EC_NO_ANSWER</td>
            <td>The end user received a call but did not answer it.</td>
            <td></td>
        </tr>
        <tr>
            <td>5801</td>
            <td>EC_USER_BUSY</td>
            <td>The end user is currently busy and can not receive a call.</td>
            <td></td>
        </tr>
        <tr>
            <td>5503</td>
            <td>EC_SERVICE_UNAVAILABLE</td>
            <td>The server failed to complete the request.	</td>
            <td></td>
        </tr>
        <tr>
            <td>5900</td>
            <td>EC_FORBIDDEN</td>
            <td>The received request was rejected.</td>
            <td></td>
        </tr>
        <tr>
            <td>5901</td>
            <td>EC_REQUEST_TIMEOUT</td>
            <td>There was no coverage for a specific destination number or the end user could not be found in time during the call.</td>
            <td></td>
        </tr>
        <tr>
            <td>5903</td>
            <td>EC_DESTINATION_NOT_FOUND</td>
            <td>The server has definitive information that the user does not exist at the domain specified in the Request-URI.</td>
            <td></td>
        </tr>
        <tr>
            <td>5902</td>
            <td>EC_INTERNAL_SERVER_ERROR</td>
            <td>The server could not fulfill the request due to some unexpected condition.</td>
            <td></td>
        </tr>
        <tr>
            <td>5907</td>
            <td>EC_TEMPORARILY_NOT_AVAILABLE</td>
            <td>Destination address is currently not available.</td>
            <td></td>
        </tr>
        <tr>
            <td>5990</td>
            <td>EC_CONNECTION_ERROR</td>
            <td>See note.</td>
            <td>Happens if there are problems with internet connection.</td>            
        </tr>
        <tr>
            <td>5991</td>
            <td>EC_UNKNOWN_WEBRTC_ERROR</td>
            <td>See note.</td>
            <td>Happens if something bad happened inside SDK during call that caused hangup. Description will contain error message or "Unknown error" if message is not available.</td>
        </tr>
    </tbody>
</table>