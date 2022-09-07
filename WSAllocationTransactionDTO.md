This structure represents the a transaction that has been paid, credited, refunded, etc.

## WSAllocationTransactionDTO

`WSAllocationTransactionDTO members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>TransactionID</td><td>Int32</td><td>The unique transaction identifier</td></tr>
<tr><td>TransactionType</td><td>String</td><td>The transaction type in short version (SI, SN, PC, PI, etc.)</td></tr>
<tr><td>InternalNumber</td><td>String</td><td>Transaction internal number. Unique per transaction type.</td></tr>
<tr><td>ExternalReference</td><td>String</td><td>External reference: this can be the transaction reference in a different filing system or a way to track back the provenance of the transaction.</td></tr>
<tr><td>AllocationEntries</td><td>[[AllocationTransactionDTO]][]</td><td>Collection of allocation details covering the allocations that have been linked to the transaction. If an invoice has received 3 payments, then there will be 3 entries in this collection for the current invoice.</td></tr>
<tr><td>AccountID</td><td>Int32 (nullable)</td><td>The Customer/Supplier internal id associated with this transaction</td></tr>
<tr><td>AccountCode</td><td>String</td><td>The Customer/Supplier Code</td></tr>
</table>