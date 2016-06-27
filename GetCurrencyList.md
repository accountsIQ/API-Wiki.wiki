**__NOTE__**: *This method is still available but obsolete. Please use [GetCurrencies](https://github.com/accountsIQ/API-Wiki/wiki/GetCurrencies) instead.*

---

The `GetCurrencyList` function retrieves the list of available currency codes. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfString GetCurrencyList(string token)
``` 
### `Visual Basic`

```vb 
Public Function GetCurrencyList(ByVal token As String) As WSResult2OfArrayOfString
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
  WSResult2OfArrayOfString currencies = ws.GetCurrencyList(auth);
  if (currencies.Status == OperationStatus.Success)
  {
      foreach (String currencyCode in currencies.Result)
      {
          // Do something with each currency code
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
  Dim currencies As WSResult2OfArrayOfString = Me.ws.GetCurrencyList(Me.auth)
  If (currencies.Status = OperationStatus.Success) Then
      Dim currencyCode As String
      For Each currencyCode In currencies.Result
        ' Do something with each currency code
      Next
  Else
    ' Examine ErrorCode to get more information on the failure
  End If
End If
```
## See Also

* [[WSResultStatus]]