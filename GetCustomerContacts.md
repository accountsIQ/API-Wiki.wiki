The `GetCustomerContacts` function retrieves all contacts for a particular Customer given its customer code from an entity. 

HelpJuice link [How do I Maintain Customer Master Records?](https://aiq.helpjuice.com/sales-system/283401-how-do-i-maintain-customer-master-records)  
HelpJuice link [Adding & Editing a Customer Account](https://aiq.helpjuice.com/sales-system/adding-&-editing-a-customer-account)  

## Declaration
### `C#` 

```c#
public WSResult2OfArrayOfWSAccountContact GetCustomerContacts(string token, string customerCode)
```
 
### `Visual Basic`

```vb
Public Function GetCustomerContacts(ByVal token As String, ByVal customerCodeAs String) As WSResult2OfArrayOfWSAccountContact
```

### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>customerCode</td><td>string</td><td>The code of the customer you want to retrieve all contacts from.</td></tr>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  var wsCustomerContacts = ws.GetCustomerContacts(auth, "TESTINTEGR");
  var customerContacts = wsCustomerContacts.Result;
}
```
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Dim customerContacts As WSResult2OfArrayOfWSAccountContact = Me.ws.GetCustomerContacts(Me.auth, "TESTINTEGR").Result
End If
```
## See Also

[[WSAccountContact]]  
[[WSResultStatus]]  
[[GetSupplierContacts]]  
[[GetAllCustomerContacts]]