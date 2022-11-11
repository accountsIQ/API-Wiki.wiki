The `GetSupplierContacts` function retrieves all contacts for a particular Supplier given its supplier code from an entity. 

HelpJuice link:  
[How do I Maintain Supplier (Vendor) Master Records?](https://aiq.helpjuice.com/purchasing/285990-how-do-i-maintain-supplier-master-records)

## Declaration
### `C#` 

```c#
public WSResult2OfArrayOfWSAccountContact GetSupplierContacts(string token, string supplierCode)
```
 
### `Visual Basic`

```vb
Public Function GetSupplierContacts(ByVal token As String, ByVal supplierCodeAs String) As WSResult2OfArrayOfWSAccountContact
```

### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>supplierCode</td><td>string</td><td>The code of the supplier you want to retrieve all contacts from.</td></tr>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  var wsSupplierContacts = ws.GetSupplierContacts(auth, "TESTINTEGR");
  var supplierContacts = wsSupplierContacts.Result;
}
```
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Dim supplierContacts As WSResult2OfArrayOfWSAccountContact = Me.ws.GetSupplierContacts(Me.auth, "TESTINTEGR").Result
End If
```
## See Also

[[WSAccountContact]]  
[[WSResultStatus]]  
[[GetCustomerContacts]]  
[[GetAllCustomerContacts]]  
[[GetAllSupplierContacts]]