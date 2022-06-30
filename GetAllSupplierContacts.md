The `GetAllSupplierContacts` function retrieves all customer contacts from each customer for a an entity.

## Declaration
### `C#` 

```c#
public WSResult2OfArrayOfWSAccountContact GetAllSupplierContacts(string token)
```
 
### `Visual Basic`

```vb
Public Function GetAllSupplierContacts(ByVal token As String) As WSResult2OfArrayOfWSAccountContact
```

### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  var wsSupplierContacts = ws.GetSupplierAllContacts(auth, "TESTINTEGR");
  var supplierContacts = wsSupplierContacts.Result;
}
```
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Dim supplierContacts As WSResult2OfArrayOfWSAccountContact = Me.ws.GetSupplierAllContacts(Me.auth, "TESTINTEGR").Result
End If
```
## See Also

[[WSAccountContact]]  
[[WSResultStatus]]  
[[GetCustomerContacts]]  
[[GetAllCustomerContacts]]  
[[GetSupplierContacts]]