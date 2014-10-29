The `GetTaxCodeList` function retrieves the list of available tax codes codes and names from the entity. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfTax GetTaxCodeList(string token)
``` 
### `Visual Basic`

```vb
Public Function GetTaxCodeList(ByVal token As String) As WSResult2OfArrayOfTax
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
  WSResult2OfArrayOfTax taxes = ws.GetTaxCodeList(auth);
  if (taxes.Status == OperationStatus.Success)
  {
      foreach (Tax tax in taxes.Result)
      {
          // Do something with each tax code
      }
  }
  else
  {
      // Examine ErrorCode to get more information on the failure
  }
}
``` 
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Dim taxes As WSResult2OfArrayOfTax = Me.ws.GetTaxCodeList(Me.auth)
  If (taxes.Status = OperationStatus.Success) Then
      Dim tax As Tax
      For Each tax In taxes.Result
        ' Do something with each tax code
      Next
  Else
    ' Examine ErrorCode to get more information on the failure
  End If
End If
```
## See Also

* [[Tax]]
* [[WSResultStatus]]