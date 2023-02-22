The `GetCurrencyHistory` receives a CurrencyCode as a parameter and retrieves the history of it, including detailed information about the Date it was changed, the Exchange Rate, etc.

## Declaration

### `C#`

```c#
public WSResult2<CurrencyHistory[]> GetCurrencyHistory(String token, String currencyCode)
``` 

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>currencyCode</td><td>String</td><td>The code of the currency for which the history is being requested.</td>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  var currencyHistoryResult = ws.GetCurrencyHistory(auth, "GBP");
  if (currencyHistoryResult.Status == OperationStatus.Success)
  {
      // Do something with the history result
  }
  else
  {
      // Examine ErrorCode to get more information on the failure
  }
}
```

## See Also
* [[CurrencyHistory]]
* [[WSCurrency]]
* [[GetCurrencies]]
* [[GetCurrencyExchangeRate]]