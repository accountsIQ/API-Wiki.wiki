The SaveBudgetData function saves the provided budget data into the company.

## Declaration

### `C#`

```c#
public WSResult SaveBudgetData(string token, WSBudgetHeader header)
```
 
### `Visual Basic`

```vb
Public Function SaveBudgetData(ByVal token As String, ByVal options as WSBudgetHeader ) As WSResult 
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>header</td><td>WSBudgetHeader</td><td>The budget data you wish to save.</td></tr>
</table>

````c#
WSBudgetHeader
{
   
}
````



## Example
The following example retrieves the budget template data for all accounts, pre-populating using budget data for 2019. including accounts with 0 movements but do not include BI Codes:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  var options = new WSBudgetOptions();
  options.Year = 2019;
  options.AccountSelection = AccuontSelection.All;
  options.ValueSelection = ValueSelection.Budget;
  options.IncludeZeroMovement = true;
  options.IncludeBiCode = false;
  WSResult2OfWSBudgetHeader result = this.ws.GetBudgetData(this.auth, WSBudgetOptions options);
  
}
``` 