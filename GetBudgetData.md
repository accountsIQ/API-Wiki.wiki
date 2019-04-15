The `GetBudgetData` function returns the budget data of the company, in the currency of the company, for the criteria supplied.

## Declaration

### `C#`

```c#
public WSResult2OfWSBudgetHeader GetBudgetData(string token, WSBudgetOptions options)
```
 
### `Visual Basic`

```vb
Public Function GetBudgetData(ByVal token As String, ByVal optionsas WSBudgetOptions) As WSResult2OfWSBudgetHeader 
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>options</td><td>WSBudgetOptions</td><td>The options you wish to apply to the budget data.</td></tr>
</table>

````c#
WSBudgetOptions
{
  AccountSelection AccountSelection, (the accounts you wish to retrieve: All | PnL | Selected)
  bool Prepopulate, (whether historical data values should be used as the data source)
  int Year, (Year you wish to use for data pre-population)
  bool IncludeBICode, (whether BI codes should be retrieved)
  bool IncludeZeroMovement, (whether accounts with 0 values should be retrieved)
  SelectedCategoryIds = string[] categories, (array of category IDs that is used when AccountSelection.Selected is set)
  ValueSelection ValueSelection (one of amt | bud | revbud)
}
````

## WSBudgetOptions Notes

### AccountSelection 

### Prepopulate

### IncludeBICode

### IncludeZeroMovement

### SelectedCategoryIds 

### ValueSelection 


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
  options.ValueSelection = ValueSelection.bud;
  options.IncludeZeroMovement = true;
  options.IncludeBiCode = false;
  WSResult2OfWSBudgetHeader result = this.ws.GetBudgetData(this.auth, WSBudgetOptions options);
  
}
``` 