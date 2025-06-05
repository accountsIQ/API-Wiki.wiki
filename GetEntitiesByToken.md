This will return a list of Entities ([[WSEntity]]) that are linked to the Integration app.
The token that is used in the call will be checked for the liked Integration app and its linked entities will be returned.

`Note:` 
This method is on only for Version 2.0 of the API. 

## Parameter List
No parameters required except for the standard header requirements.

<table>
<tr><th></th><th>Type</th><th>Description</th></tr>
<tr><td>Token</td><td>String</td><td>OAuth Token retrieved from TokenGet or TokenRefresh</td>
<tr><td>Entity</td><td>string</td><td>Any entity that you know is linked to the Integration Application</td>
</table>


## See Also
* [[WSEntity]]