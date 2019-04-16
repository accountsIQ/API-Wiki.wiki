The `GetBudgetData` function returns the budget data of the company, in the currency of the company, for the criteria supplied.

## Declaration

### `C#`

```c#
public WSResult2OfWSBudgetHeader GetBudgetData(string token, WSBudgetOptions options)
```
 
### `Visual Basic`

```vb
Public Function GetBudgetData(ByVal token As String, ByVal options as WSBudgetOptions) As WSResult2OfWSBudgetHeader 
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>options</td><td>[[WSBudgetOptions]]</td><td>The options you wish to apply to the budget data.</td></tr>
</table>

````c#
WSBudgetOptions
{
  AccountSelection AccountSelection, 
  bool Prepopulate, 
  int Year, 
  bool IncludeBICode, 
  bool IncludeZeroMovement, 
  string[] SelectedCategoryIds,
  ValueSelection ValueSelection 
}
````

### AccountSelection 
The accounts you wish to retrieve: All | PnL | Selected

All: All Gl Accounts.

PnL: Only Profit and Loss Gl Accounts.

Selected: Only Gl Accounts belonging to the selected categories. (To select a category add the Id to SelectedCategoryIds)

### Prepopulate
Whether historical data values should be used as the data source.

### Year
Year you wish to use for data pre-population.

### IncludeBICode
Whether data should be broken down by BI code.
If set, this will retrieve the values set on Gl Accounts by BI Code.
If not set, any values set on a BI Code will summed to the Gl Account balance. 


### IncludeZeroMovement
Whether accounts with 0 values should be retrieved.
If not set, Gl Accounts with 0 balance will not be returned.

### SelectedCategoryIds 
An array of category IDs for which you wish to retrieve accounts. 
It is only processed when 'Selected' is set as the AccountSelection.

### ValueSelection 
The type of the value to prepopulate: Amount | Budget | RevisedBudget

Amount: Use the actual account balance values.

Budget: Use the budget values

RevisedBudget: Use the revised budget values.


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