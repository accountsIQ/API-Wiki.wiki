The `GetOrdersByPaged` method returns a the list of transactions matching a set of other filters specified on the query sent in the request.  
The maximum number of records returned per call is 10,000 transactions - if your query returns more rows you'll need to use the "Skip" parameter to get the next page of results.

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>query</td><td>WSGetOrdersByQuery</td><td>This contains the filter and details of your query.</td></tr>
</table>

The query itself follows this structure `WSGetOrdersByQuery` with the following members:

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Mandatory</th></tr>
<tr><td>FromDate</td><td>DateTime</td><td>Any Order must have a Transaction Date after to this date if given (inclusive).</td><td>Yes</td></tr>
<tr><td>ToDate</td><td>DateTime</td><td>Any Order must have a Transaction Date before to this date if given (inclusive).</td><td>Yes</td></tr>
<tr><td>FromCreationDate</td><td>DateTime</td><td>Any Order created after this date (inclusive).</td><td>Yes</td></tr>
<tr><td>ToCreationDate</td><td>DateTime</td><td>Any Order created before this date (inclusive).</td><td>Yes</td></tr>
<tr><td>Skip</td><td>int</td><td>Number of records to skip</td><td>No</td></tr>
<tr><td>AccountIDsFilter</td><td>Int32[]</td><td>Limits the result set to orders linked to the account IDs (customer or supplier IDs).</td><td>No</td></tr>
<tr><td>DepartmentIDsFilter</td><td>String[]</td><td>Limits the result set to orders having at least one line bearing any of the given department(analysis codes) IDs.</td><td>No</td></tr>
<tr><td>OrderIDsFilter</td><td>Int32[]</td><td>Limits the result set to orders with the IDs.</td><td>No</td></tr>
<tr><td>TypesFilter</td><td>String[]</td><td>Limits the result set to orders with a type in the provided list. "PO", "SO"</td><td>No</td></tr>
<tr><td>Status</td><td>String</td><td>Limits the result set to orders having the status required, i.e. "Reserved","PartiallyDelivered","FullyDelivered,"Complete","Closed"</td><td>No</td></tr>
<tr><td>Ledger</td><td>String</td><td>Limits the result set to orders having the Ledger required, i.e. "Sales","Purchases"</td><td>No</td></tr>
<tr><td>OrderNumbers</td><td>Array of Strings</td><td>Limits results to a set of orders linked the order. Helpful if you only have the Order numbers available.</td><td>No</td></tr>
<tr><td>FromLastModifiedDateInUTC</td><td>DateTime</td><td>Only return data modified on/after this date in UTC time zone.</td><td>No</td></tr>
</table>


## Example
### `C#`

Here is an example of a system requesting all orders created between the 1st of September 2014 and the 20th of September 2014 with status "Posted:

```c#
Integration ws = new Integration();

String auth = "";// See Authentication page for more
if( auth != null )
{
      var query = new WSGetOrdersByQuery()
      {
            Status = "Complete",
            FromDate = DateTime.Parse("2014-09-1"),
            ToDate = DateTime.Parse("2014-09-20")
      };
      var orders = ws.GetOrdersByPaged(auth, query);

      if( orders.Status == OperationStatus.Success )
      {
            Console.WriteLine(String.Format("Found {0} orders", orders.Result.Count));
            foreach(var order in orders.Result)
            {
                  Console.WriteLine(String.Format("Order [{0}] {1} on the {2} for {3}:", order.OrderID, order.AccountCode, order.CreationDate, order.GrossAmount));

            }
      }
}
```

## See Also

* [[Order]]
* [[WSResultStatus]]