The `GetBankList` function retrieves the list of available bank from an entity. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfBank GetBankList(string token)
```

### `Visual Basic`

```vb
Public Function GetBankList(ByVal token As String) As WSResult2OfArrayOfBank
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
if( auth != null )
{
  WSResult2OfArrayOfBank routes = this.ws.GetBankList(this.auth);
  if (routes.Status == OperationStatus.Success)
  {
      foreach (Bank route in routes.Result)
      {
      }
  }
}
``` 
### `Visual Basic`

```vb
Dim ws As New Integration_1_1

Dim auth As String = ws.Login(entityID, partnerKey, userKey)      
If (Not Me.auth Is Nothing) Then
  Dim routes As WSResult2OfArrayOfBank = Me.ws.GetBankList(Me.auth)
  If (routes.Status = OperationStatus.Success) Then
      Dim route As Bank
      For Each route In routes.Result
      Next
  End If
End If
```
## See Also
 
* [[Bank]]
* [[WSResultStatus]]