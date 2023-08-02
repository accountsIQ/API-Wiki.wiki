The `GetAttachedDocumentList` function loads documents attached to the linked master type and master ID provided.

## Declaration

### `C#`

```c#
public WSResult2<WSDocumentHeader[]> GetAttachedDocumentList(String token, WSMasterTypeEnum masterType, String masterID)
``` 

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>masterType</td><td>[[WSMasterTypeEnum]]</td><td>The master type that will searched for</td></tr>
<tr><td>masterID</td><td>String</td><td>The ID of the master type</td></tr>
</table>

## See Also
* [[WSMasterTypeEnum]]