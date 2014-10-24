The `GetSupplier` function retrieves a single Supplier given its Supplier code from an entity. 

## Declaration

### `C#`

```c# 
public WSResult2OfSupplier GetSupplier(string token, string SupplierCode)
```
 
### `Visual Basic`

```vb
Public Function GetSupplier(ByVal token As String, ByVal SupplierCode As String) As WSResult2OfSupplier
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>SupplierCode</td><td>String</td><td>The code of the Supplier to retrieve.</td>
</table>

## Example
The following example checks the validity of the current Supplier defaults:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  WSResult2OfSupplier wsSupplier = ws.GetSupplier(auth, "TESTINTEGR");
  Supplier Supplier = wsSupplier.Result;
}
```
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Dim Supplier As Supplier = Me.ws.GetSupplier(Me.auth, "TESTINTEGR").Result
End If
```
## See Also

* [[Supplier]]
* [[WSResultStatus]]