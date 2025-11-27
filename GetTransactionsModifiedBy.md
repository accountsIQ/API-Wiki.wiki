The `GetTransactionsModifiedBy` method returns a the list of Modified and Deleted transactions matching a set of other filters specified on the query sent in the request.

The maximum number of records returned per call is 10,000 transactions - if your query returns more rows you'll need to use the "Skip" parameter to get the next page of results.

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>query</td><td>WSGetTransactionsByQuery</td><td>This contains the filter and details of your query.</td></tr>
</table>

The query itself follows this structure `WSGetTransactionsByQuery` with the following members:

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Mandatory</th></tr>
<tr><td>FromDate</td><td>DateTime</td><td>Any transaction must have a transaction date after to this date if given (inclusive).</td><td>No</td></tr>
<tr><td>ToDate</td><td>DateTime</td><td>Any transaction must have a transaction date before to this date if given (inclusive).</td><td>No</td></tr>
<tr><td>FromCreationDate</td><td>DateTime</td><td>Any transaction must have a creation date after to this date if given (inclusive).</td><td>No</td></tr>
<tr><td>ToCreationDate</td><td>DateTime</td><td>Any transaction must have a creation date before to this date if given (inclusive).</td><td>No</td></tr>
<tr><td>Skip</td><td>Integer</td><td>Number of rows to skip.</td><td>No</td></tr>
<tr><td>TypesFilter</td><td>String[]</td><td>Limits the result set to transactions with a type in the provided list. See [[TransactionTypes]] for the list of all transaction types.</td><td>No</td></tr>
<tr><td>AccountIDsFilter</td><td>Int32[]</td><td>Limits the result set to transactions linked to the account IDs (customer or supplier IDs).</td><td>No</td></tr>
<tr><td>TransactionIDsFilter</td><td>Int32[]</td><td>Limits the result set to transactions linked to the transacion IDs.</td><td>No</td></tr>
<tr><td>DepartmentIDsFilter</td><td>String[]</td><td>Limits the result set to transactions having at least one line bearing any of the given department IDs.</td><td>No</td></tr>
<tr><td>FromPeriodDate</td><td>DateTime</td><td>Any transaction must have a period start date after to this date if given (inclusive).</td><td>No</td></tr>
<tr><td>ToPeriodDate</td><td>DateTime</td><td>Any transaction must have a period end date before to this date if given (inclusive).</td><td>No</td></tr>
<tr><td>ExcludeReconciliationInformation</td><td>Boolean</td><td>If true won't return transactions related to reconciliation process.</td><td>No</td></tr>
</table>


## Example
### `C#`

Here is an example of a system requesting all transactions Modified or Deleted between the 1st of September 2020 and the 20th of September 2020 with at least one of transaction bearing any of "GENERAL", "OFFICE" department IDs:

```c#
Integration ws = new Integration();

String auth = "";// See Authentication page for more
if( auth != null )
{
      var query = new WSGetTransactionsByQuery()
      {
            FromDate = DateTime.Parse("2020-09-1"),
            ToDate = DateTime.Parse("2020-09-20"),
            DepartmentIDsFilter = new String[]{ "GENERAL", "OFFICE" }
      };
      var transactions = ws.GetTransactionsModifiedBy(auth, query);

      if( transactions.Status == OperationStatus.Success )
      {
            Console.WriteLine(String.Format("Found {0} transactions", transactions.Result));
            foreach(var transaction in transactions.Result)
            {
                  Console.WriteLine(String.Format("Transaction [{0}] is on {1} Status {2}. Account {3} on the {4} for amount {5}:", transaction.TransactionID, transaction.Status, transaction.AccountCode, transaction.TransactionDate, transaction.ControlAmount));
                  foreach(var line in transaction.LineDetails)
                  {
                        Console.WriteLine(String.Format("\t- {0} on {1} with department {2} {3}", line.Amount, line.GLAccountCode, line.DeparmentID, line.IsControlLine ? "[Control]" : line.IsTaxLine ? "[Tax]" : ""));
                  }
            }
      }
}
```

## See Also

* [[WSChangedTransactionSummary]]