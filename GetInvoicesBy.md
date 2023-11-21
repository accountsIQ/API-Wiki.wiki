The `GetInvoicesBy` method returns a the list of transactions matching a set of other filters specified on the query sent in the request.
The maximum number of records returned per call is 1,000 transactions - if your query returns more rows you'll need to use the "Skip" parameter to get the next page of results.

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>query</td><td>WSGetInvoicesByQuery</td><td>This contains the filter and details of your query.</td></tr>
</table>

The query itself follows this structure `WSGetInvoicesByQuery` with the following members:

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Mandatory</th></tr>
<tr><td>FromDate</td><td>DateTime</td><td>Any invoice must have a date after to this date if given (inclusive).</td><td>Yes</td></tr>
<tr><td>ToDate</td><td>DateTime</td><td>Any invoice must have a date after to this date if given (inclusive).</td><td>Yes</td></tr>
<tr><td>FromCreationDate</td><td>DateTime</td><td>Any invoice created after this date(inclusive).</td><td>Yes</td></tr>
<tr><td>ToCreationDate</td><td>DateTime</td><td>Any invoice created before this date(inclusive).</td><td>Yes</td></tr>
<tr><td>Skip</td><td>int</td><td>Number of records to skip</td><td>No</td></tr>
<tr><td>Limit</td><td>int</td><td>Limit the amount records returned. This can be used in tandem with Skip to page through results.</td><td>No</td></tr>
<tr><td>TypesFilter</td><td>String[]</td><td>Limits the result set to invoices with a type in the provided list. "PI", "PN", "SI", "SN"</td><td>No</td></tr>
<tr><td>AccountIDsFilter</td><td>Int32[]</td><td>Limits the result set to invoices linked to the account IDs (customer or supplier IDs).</td><td>No</td></tr>
<tr><td>DepartmentIDsFilter</td><td>String[]</td><td>Limits the result set to invoices having at least one line bearing any of the given department IDs.</td><td>No</td></tr>
<tr><td>InvoiceIDsFilter</td><td>Int32[]</td><td>Limits the result set to invoices with the IDs.</td><td>No</td></tr>
<tr><td>Status</td><td>String</td><td>Limits the result set to invoices having the status required, i.e. "Posted"</td><td>No</td></tr>

<tr><td>OrderBy</td><td>string</td><td>Return results in a particular order. Currently only supports Create date. Parameter must be 'creationdate', if you want to order by Creation date, omit otherwise </td><td>No</td></tr>
<tr><td>FromLastModifiedDateInUTC</td><td>DateTime</td><td>Only return data modified on/after this date in UTC time zone.</td><td>No</td></tr>
</table>


## Example
### `C#`

Here is an example of a system requesting all invoices created between the 1st of September 2014 and the 20th of September 2014 with status "Posted:

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
      var query = new WSGetInvoicesByQuery()
      {
            Status = "Posted",
            FromDate = DateTime.Parse("2014-09-1"),
            ToDate = DateTime.Parse("2014-09-20")
      };
      var invoices = ws.GetInvoicesBy(auth, query);

      if( invoices.Status == OperationStatus.Success )
      {
            Console.WriteLine(String.Format("Found {0} invoices", invoices.Result.Count));
            foreach(var invoice in invoices.Result)
            {
                  Console.WriteLine(String.Format("Invoice [{0}] {1} on the {2} for {3}:", invoice.InvoiceID, invoice.AccountCode, invoice.CreationDate, invoice.GrossAmount));

            }
      }
}
```

## See Also

* [[Invoice]]
* [[WSResultStatus]]