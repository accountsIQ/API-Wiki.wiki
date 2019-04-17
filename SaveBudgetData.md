The SaveBudgetData function saves the provided budget data into the company.

## Declaration

### `C#`

```c#
public WSResult2OfWSBudgetHeader SaveBudgetData(string token, WSBudgetHeader header)
```
 
### `Visual Basic`

```vb
Public Function SaveBudgetData(ByVal token As String, ByVal options as WSBudgetHeader ) As WSResult2OfWSBudgetHeader 
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>header</td><td>[[WSBudgetHeader]]</td><td>The budget data you wish to save.</td></tr>
</table>


## Example
The following example retrieves the budget template data for all accounts for the year 2019.
The budget values are increased by 10% and then saved as 2020 budget.

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  //Get 2019 Budget data 
  var options = new WSBudgetOptions();
  options.Year = 2019;
  options.AccountSelection = AccuontSelection.All;
  options.ValueSelection = ValueSelection.Budget;
  options.IncludeZeroMovement = true;
  options.IncludeBiCode = false;
  WSResult2OfWSBudgetHeader initialResult = this.ws.GetBudgetData(this.auth, WSBudgetOptions options);
  
  //Update the values by 10% and store as 2020 budget
  initialResult.Result.Year = 2020;
  initialResult.Result.DataType = Integration_1_1.BudgetDataType.Budget;
  initialResult.result.Entries.ForEach(entry=>
    entry.Data.Value *= 1.10;
  );

  var updateResult = ws.SaveBudgetData(auth, initialResult.Result);

  if (updateResult.Status != OperationStatus.Success)
  {
    // The operation failed
    // Log updateResult.ErrorCode
    Console.Write("Failed to save budget data.");
  }
  else
  {
    Console.Write("2020 budget data saved.");
  }
  

}
``` 