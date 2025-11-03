The `GetSupplier`function retrieves a single [[Supplier]] given its supplier code from an entity. 

## Declaration
### `C#` 

```c#
public WSResult2OfSupplier GetSupplier(string token, string suppliercode)
```
 
### `Visual Basic`

```vb
Public Function GetSupplier(ByVal token As String, ByVal supplier As String) As WSResult2OfSupplier
```

### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>supplierCode</td><td>string</td><td>The code of the supplier to retrieve.</td></tr>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = "";// See Authentication page for more
if (auth != null)
{
  WSResult2OfSupplier wssupplier = ws.GetSupplier(auth, "TESTINTEGR");
  Supplier supplier = wssupplier.Result;
}
```
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = "" // See Authentication page for more
If (Not Me.auth Is Nothing) Then
  Dim supplier As Supplier = Me.ws.GetSupplier(Me.auth, "TESTINTEGR").Result
End If
```
## See Also

[[Supplier]]  
[[WSResultStatus]]

[[GetSupplierNotes]]  