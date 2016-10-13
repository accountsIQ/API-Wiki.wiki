The `GetTransactionsByExternalReference` method returns a the list of transactions matching this reference (up to 2000) based on the external reference given and a set of other filters.

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>query</td><td>WSGetTransactionsByExternalReferenceQuery</td><td>This contains the filter and details of your query.</td></tr>
</table>

The query itself follows this structure `WSAccountActivitySummary` with the following members:

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Mandatory</th></tr>
<tr><td>ExternalReference</td><td>String</td><td>The external reference used to find transactions.</td><td>Yes</td></tr>
<tr><td>FromDate</td><td>DateTime</td><td>Any transaction must have a date posterior to this date if given (inclusive).</td><td>No</td></tr>
<tr><td>ToDate</td><td>DateTime</td><td>Any transaction must have a date posterior to this date if given (inclusive).</td><td>No</td></tr>
<tr><td>TypesFilter</td><td>String[]</td><td>Limits the result set to transactions with a type in the provided list. See [[TransactionTypes]] for the list of all transaction types.</td><td>No</td></tr>
<tr><td>AccountIDsFilter</td><td>Int32[]</td><td>Limits the result set to transactions linked to the account IDs (customer or supplier IDs).</td><td>No</td></tr>
<tr><td>InvoiceIDsFilter</td><td>Int32[]</td><td>Limits the result set to transactions of type SI, SN, PI or PN with the matching IDs, excluding batch invoices/notes. The IDs are usually retrieved upon creation using the SaveInvoiceGetBackInvoiceID method.</td><td>No</td></tr>
<tr><td>DepartmentIDsFilter</td><td>String[]</td><td>Limits the result set to transactions having at least one line bearing any of the given department(analysis codes) IDs.</td><td>No</td></tr>
</table>


## Example
### `C#`

Here is an example of a system requesting all transactions matching the external reference "Direct Debit" made between the 1st of September 2014 and the 20th of September 2014 with at least one of transaction bearing any of "GENERAL", "OFFICE" department IDs:

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
      var query = new WSGetTransactionsByExternalReferenceQuery()
      {
            ExternalReference = "Direct Debit",
            FromDate = DateTime.Parse("2014-09-1"),
            ToDate = DateTime.Parse("2014-09-20"),
            DepartmentIDsFilter = new String[]{ "GENERAL", "OFFICE" }
      };
      var transactions = ws.GetTransactionsByExternalReference(auth, query);

      if( transactions.Status == OperationStatus.Success )
      {
            Console.WriteLine(String.Format("Found {0} transactions", transactions.Result));
            foreach(var transaction in transactions.Result)
            {
                  Console.WriteLine(String.Format("Transaction [{0}] {1} on the {2} for {3}:", transaction.TransactionID, transaction.AccountCode, transaction.TransactionDate, transaction.ControlAmount));
                  foreach(var line in transaction.LineDetails)
                  {
                        Console.WriteLine(String.Format("\t- {0} on {1} with department {2} {3}", line.Amount, line.GLAccountCode, line.DeparmentID, line.IsControlLine ? "[Control]" : line.IsTaxLine ? "[Tax]" : ""));
                  }
            }
      }
}
```

## See Also

* [[WSTransactionSummary]]