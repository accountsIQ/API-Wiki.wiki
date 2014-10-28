The `GetSupplierDefaults` function retrieves all default values used when creating new Suppliers. 

## Declaration
### `C#`

```c#
public WSResult2OfAccountDefaults GetSupplierDefaults(string token)
```
 
### `Visual Basic`

```vb 
Public Function GetSupplierDefaults(ByVal token As String) As WSResult2OfAccountDefaults
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

## Example
The following example loads the current Supplier defaults.

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  WSResult2OfAccountDefaults defaults = this.ws.GetSupplierDefaults(this.auth);
  if( defaults.Status == OperationStatus.SUCCESS )
  {
    String controlAccount = defaults.ControlGLAccountCode;
    // ...
  }
}
```
 
### `Visual Basic`

```vb
Dim ws As New Integration_1_1

Dim auth As String = ws.Login(entityID, partnerKey, userKey)      
If (Not Me.auth Is Nothing) Then
  Dim defaults As WSResult2OfAccountDefaults = Me.ws.GetSupplierDefaults(Me.auth)
  If (defaults.Status = OperationStatus.Success) Then
      Dim controlAccount As String
      controlAccount = defaults.ControlGLAccountCode
      ' ...
  End If
End If
```
## See Also

* [[AccountDefaults]]
* [[WSResultStatus]]