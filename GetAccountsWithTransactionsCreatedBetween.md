The `GetAccountsWithTransactionsCreatedBetween` method returns a summary of customers/suppliers activity based on a date range and a transaction type filter. This allows a third party system to check if a set of customers or suppliers has had any transactions of interests created since the last time it was checked for example. This can be run against all customers/suppliers or a selected sub-range.

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>ledger</td><td>String</td><td>Must be either `Sales` (for customers) or `Purchases` (for suppliers). Anything else will be rejected.</td></tr>
<tr><td>since</td><td>DateTime</td><td>Start of the filtering date range (inclusive). Use it to limit the number of records returned. Any allocation that has taken place before this date will not be returned to the caller.</td></tr>
<tr><td>until</td><td>DateTime</td><td>End of the filtering date range (exclusive). Use it to limit the number of records returned. Any allocation that has taken place after or on this date will not be returned to the caller.</td></tr>
<tr><td>typesFilter</td><td>String</td><td>A comma separated list of transaction types used to filter the transactions that will as activity on the account. One only interested in invoices and payments, but not adjustment journals would pass in "SI,SN". Passing a null/blank de-activates this filter.</td></tr>
<tr><td>fromAccountCode</td><td>String</td><td>Start of the filtering account range (inclusive). Use it to limit the number of records returned. Any allocation on a customer or supplier whose account code falls before (in latin binary sorting order) this value will not be returned. Can be null.</td></tr>
<tr><td>toAccountCode</td><td>String</td><td>End of the filtering account range (inclusive). Use it to limit the number of records returned. Any allocation on a customer or supplier whose account code falls after (in latin binary sorting order) this value will not be returned. Can be null.</td></tr></table>

## Example
### `C#`

Here is an example of a system requesting for the activity on all customers whose code is between A and E during the last 5 days:

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
      var activitySummary = ws.GetAccountsWithTransactionsCreatedBetween(auth, "Sales", DateTime.Now.AddDays(-5), DateTime.Now, "SI,SN", "A", "E");

      foreach(var customerActivity in activitySummary.Result)
      {
            Console.WriteLine(String.Format("The customer {0} had {1} invoices/credit notes for a total amount of {2}", customerActivity.AccountCode, customerActivity.NumberOfTransactions, customerActivity.TotalGrossAmount));
      }
}
```

## See Also

* [[WSAccountActivitySummary]]