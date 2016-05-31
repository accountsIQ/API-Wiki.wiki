This structure represents the allocations that have happened on the system for a given company.

## WSAllocationSummaryDTO

`WSAllocationSummaryDTO members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>AccountID</td><td>Int32</td><td>The unique account (customer or supplier) ID</td></tr>
<tr><td>AccountCode</td><td>String</td><td>The customer or supplier code.</td></tr>
<tr><td>Ledger</td><td>LedgerType</td><td>Sales|Purchases. Sales indicates a customer, Purchases a supplier.</td></tr>
<tr><td>Allocations</td><td>[[WSAllocationTransactionDTO]][]</td><td>A collection of information record on the transactions that have been allocated.</td></tr>
</table>