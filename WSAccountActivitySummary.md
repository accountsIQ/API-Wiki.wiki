This structure represents a summary of the activity on some customers/suppliers.

## WSAccountActivitySummary

`WSAccountActivitySummary members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>AccountID</td><td>Int32</td><td>The unique account (customer or supplier) ID</td></tr>
<tr><td>AccountCode</td><td>String</td><td>The customer or supplier code.</td></tr>
<tr><td>Ledger</td><td>LedgerType</td><td>Sales|Purchases. Sales indicates a customer, Purchases a supplier.</td></tr>
<tr><td>NumberOfTransactions</td><td>int</td><td>The number of transactions that have happened (>0).</td></tr>
<tr><td>TotalGrossAmount</td><td>Decimal</td><td>The total gross amount, in the customer/supplier currency, of all the transactions that have happened.</td></tr>
</table>