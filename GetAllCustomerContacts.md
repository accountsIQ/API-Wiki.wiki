The `GetAllCustomerContacts` function retrieves all customer contacts from each customer for a an entity. 

HelpJuice link [How do I Maintain Customer Master Records?](https://aiq.helpjuice.com/sales-system/283401-how-do-i-maintain-customer-master-records)  
HelpJuice link [Adding & Editing a Customer Account](https://aiq.helpjuice.com/sales-system/adding-&-editing-a-customer-account)  

## Declaration
### `C#` 

```c#
public WSResult2OfArrayOfWSAccountContact GetAllCustomerContacts(string token)
```
 
### `Visual Basic`

```vb
Public Function GetAllCustomerContacts(ByVal token As String) As WSResult2OfArrayOfWSAccountContact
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
  var wsCustomerContacts = ws.GetAllCustomerContacts(auth).Result;
  var customerContacts = wsCustomerContacts.Result;
}
```
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Dim customerContacts As WSResult2OfArrayOfWSAccountContact = Me.ws.GetAllCustomerContacts(Me.auth).Result
End If
```
## See Also

[[WSAccountContact]]  
[[WSResultStatus]]  
[[GetAllSupplierContacts]]  
[[GetSupplierContacts]]  
[[GetCustomerContacts]]
