The `GetNewCustomerFromDefaults` returns a new customer pre-populated with the customer defaults values. 

The system maintains a set of default settings for each new customer created in the system. This is maintainable from the front-end. 

Important Note: 
The returned customer has not yet been created in the system and needs to be saved using the `UpdateCustomer` method.  

## Declaration

### `C#`

```c#
public WSResult2OfCustomer GetNewCustomerFromDefaults(string token, string customerCode)
```
### `Visual Basic`

```vb
Public Function GetNewCustomerFromDefaults(ByVal token As String, ByVal customerCode As String) As WSResult2OfCustomer
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  WSResult2OfCustomer it = ws.GetNewCustomerFromDefaults(auth);
  Assert.IsTrue(it.Result != null);
  Assert.IsTrue(it.Status == OperationStatus.Success);
}
```
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not auth Is Nothing) Then
  Dim it As WSResult2OfCustomer = Me.ws.GetNewCustomerFromDefaults(Me.auth)
  Assert.IsTrue((Not it.Result Is Nothing))
  Assert.IsTrue((it.Status = OperationStatus.Success))
End If
```
See Also

* [[Customer]]
* [[WSResultStatus]]