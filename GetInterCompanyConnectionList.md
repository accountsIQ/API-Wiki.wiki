The `GetInterCompanyConnectionList` function returns a list of valid inter-company connections.

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfWSInterCompanyConnection GetInterCompanyConnectionList(string token)
```
 
### `Visual Basic`

```vb
Public Function GetInterCompanyConnectionList(ByVal token As String) As WSResult2OfArrayOfWSInterCompanyConnection
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
</table>

Please see [[WSInterCompanyConnection]] for the detail of the return type.

## Example
The following example retrieves the list of all valid inter-company connections for entity:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  WSResult2OfWSBankAccountBalance result = this.ws.GetInterCompanyConnectionList(this.auth);
}
``` 

## See Also

* [[WSInterCompanyConnection]]
* [[WSInterCompanyConnectionData]]