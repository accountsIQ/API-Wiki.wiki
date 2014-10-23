The `GetCustomerDefaults` function retrieves all default values used when creating new customers. 

## Declaration

### `C#`

```c#
public WSResult2OfAccountDefaults GetCustomerDefaults(string token)
```
### `Visual Basic`

```vb
Public Function GetCustomerDefaults(ByVal token As String) As WSResult2OfAccountDefaults

```

## Parameter List
Parameter Type Description 

<table>
<tr><th>token</th><th>String</th><th>The session token retrieved during authentication.</th></tr>
</table>

## Example
The following example loads the current customer defaults.

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  WSResult2OfAccountDefaults defaults = this.ws.GetCustomerDefaults(this.auth);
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
  Dim defaults As WSResult2OfAccountDefaults = Me.ws.GetCustomerDefaults(Me.auth)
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