The `GetCompanyInformation` function retrieves information on the company from which the integration has been authorized. 

## Declaration

### `C#`

```c#
public WSResultOfWSCompanyInformation GetCompanyInformation(string token)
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
  var info = ws.GetCompanyInformation(auth);
  Assert.AreEqual(OperationStatus.Success, info.Status);
  Assert.IsNotNull(info.Result);

  Console.WriteLine("The company " + info.Result.CompanyName + " uses " + info.Result.BaseCurrencyCode + " as its base currency.");
}
``` 

## See Also

* [[WSCompanyInformation]]
* [[WSResultStatus]]