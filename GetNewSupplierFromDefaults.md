The `GetNewSupplierFromDefaults` returns a new Supplier pre-populated with the Supplier defaults values. 

The system maintains a set of default settings for each new Supplier created in the system. This is maintainable from the front-end. 

Important Note: 
The returned Supplier has not yet been created in the system and needs to be saved using the `UpdateSupplier` method.  

##Declaration

### `C#`

```c#
public WSResult2OfSupplier GetNewSupplierFromDefaults(string token, string SupplierCode)
```
### `Visual Basic`

```vb 
Public Function GetNewSupplierFromDefaults(ByVal token As String, ByVal SupplierCode As String) As WSResult2OfSupplier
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
  WSResult2OfSupplier it = ws.GetNewSupplierFromDefaults(auth);
  Assert.IsTrue(it.Result != null);
  Assert.IsTrue(it.Status == OperationStatus.Success);
}
```
### `Visual Basic`

```vb 
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not auth Is Nothing) Then
  Dim it As WSResult2OfSupplier = Me.ws.GetNewSupplierFromDefaults(Me.auth)
  Assert.IsTrue((Not it.Result Is Nothing))
  Assert.IsTrue((it.Status = OperationStatus.Success))
End If
```
##See Also

* [[Supplier]]
* [[WSResultStatus]]