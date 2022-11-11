The `GetAllSupplierContacts` function retrieves all customer contacts from each customer for a an entity.

HelpJuice link:  
[How do I Maintain Supplier (Vendor) Master Records?](https://aiq.helpjuice.com/purchasing/285990-how-do-i-maintain-supplier-master-records)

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
  var wsSupplierContacts = ws.GetAllSupplierContacts(auth, "TESTINTEGR");
  var supplierContacts = wsSupplierContacts.Result;
}
```
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Dim supplierContacts As WSResult2OfArrayOfWSAccountContact = Me.ws.GetAllSupplierContacts(Me.auth).Result
End If
```
## See Also

[[WSAccountContact]]  
[[WSResultStatus]]  
[[GetAllCustomerContacts]]  
[[GetCustomerContacts]]  
[[GetSupplierContacts]]