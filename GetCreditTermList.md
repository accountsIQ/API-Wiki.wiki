The `GetCreditTermList` function retrieves the list of available `CreditTerms` from the entity. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfCreditTerm GetCreditTermList(string token)
```
 
### `Visual Basic`

```vb 
Public Function GetCreditTermList(ByVal token As String) As WSResult2OfArrayOfCreditTerm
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
  WSResult2OfArrayOfCreditTerm wsctlist = ws.GetCreditTermList(auth);
  Assert.IsNotNull(wsctlist);
  Assert.IsNotNull(wsctlist.Result);
  // Do something with each credit term
}
``` 
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Dim wsctlist As WSResult2OfArrayOfCreditTerm = Me.ws.GetCreditTermList(Me.auth)
  Assert.IsNotNull(wsctlist)
  Assert.IsNotNull(wsctlist.Result)
End If
```
## See Also

* [[CreditTerm]]
* [[WSResultStatus]]