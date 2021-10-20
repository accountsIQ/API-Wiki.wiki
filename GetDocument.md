The `GetDocument` function loads a specific document attached to the linked master type and master ID provided.
## Declaration

### `C#`

```c#
public WSResult2<WSDocument> GetDocument(String token, WSMasterTypeEnum masterType, String masterID, int documentID)
``` 

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>masterType</td><td>WSMasterTypeEnum</td><td>	The master type that will searched for</td></tr>
<tr><td>masterID</td><td>String</td>The ID of the master type<td></td></tr>
<tr><td>documentID</td><td>int</td><td>ID of the document</td></tr>
</table>

## See Also
* [[WSMasterTypeEnum]]