The `CheckCustomerDefaultsValidity` function indicates whether the Customer defaults currently saved in the system are valid or not. They could be invalid following an import which changed all GL categories and tax codes for example. 

This way, it is possible to determine whether the defaults are correct and can be used to create new codes or need to be adjusted with the `GetCustomerDefaults`/`SaveCustomerDefaults` methods. 

## Declaration

### `C#`

```c#
public WSResult2OfBoolean CheckCustomerDefaultsValidity(string token)
```
 
### `Visual Basic`

```vb
Public Function CheckCustomerDefaultsValidity(ByVal token As String) As WSResult2OfBoolean
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

## Example
The following example checks the validity of the current Customer defaults:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  WSResult2OfBoolean validity = this.ws.CheckCustomerDefaultsValidity(this.auth);
  // etc.
}
``` 
### `Visual Basic`

```vb
Dim ws As New Integration_1_1

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Dim validity As WSResult2OfBoolean = Me.ws.CheckCustomerDefaultsValidity(Me.auth)
  ' etc.
End If
```
## See Also

* [[AccountDefaults]]
* [[WSResultStatus]]