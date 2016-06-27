The `GetCurrencies` function retrieves the list of available currencies, including detailed information on each currency.

## Declaration

### `C#`

```c#
public WSResult2<WSCurrency[]> GetCurrencies(String token)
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
  WSResult2OfArrayOfWSCurrency currencies = ws.GetCurrencies(auth);
  if (currencies.Status == OperationStatus.Success)
  {
      foreach (WSCurrency currency in currencies.Result)
      {
        Console.WriteLine("Currency: " + currency.CurrencyCode);
        Console.WriteLine(" -> Base Currency: " + (currency.IsBaseCurrency ? "yes" : "no"));
        Console.WriteLine(" -> Exchange Rate: " + currency.ExchangeRate.ToString());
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