This structure represents a transaction that has been used to pay an invoice, debit note, etc. There may be multiple lines for the same transaction ID due to one transaction being used multiple times during allocations.

## WSAllocationEntryDTO

`WSAllocationEntryDTO members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>AllocatedToTransactionID</td><td>Int32</td><td>The unique transaction identifier</td></tr>
<tr><td>AllocatedToTransactionType</td><td>String</td><td>The transaction type in short version (SR, SN, PP, PN, etc.)</td></tr>
<tr><td>AllocatedToInternalNumber</td><td>String</td><td>Transaction internal number. Unique per transaction type.</td></tr>
<tr><td>AllocatedToExternalReference</td><td>String</td><td>External reference: this can be the transaction reference in a different filing system or a way to track back the provenance of the transaction.</td></tr>
<tr><td>AllocationAmount</td><td>Decimal</td><td>Amount of the payment that has been used to pay the invoice. If a 100e invoice exists and a 200e payment exists and 50e was used from that payment to pay against the invoice, this field will have 50e on it.</td></tr>
<tr><td>AllocationDate</td><td>DateTime</td><td>Date on which the allocation took place. This is, for instance, the PP's Creation Date.</td></tr>
<tr><td>AllocationId</td><td>Int32</td><td>The unique identifier for the allocation</td></tr>
<tr><td>AllocationUserId</td><td>Int32</td><td>The unique identifier of the user who created the allocation.</td></tr>
<tr><td>AllocationCreationDate</td><td>Int32</td><td>The exact moment when the allocation was created by the system.</td></tr>
<tr><td>AllocatedToTransactionDate</td><td>DateTime</td><td>The date of the transaction.</td></tr>
<tr><td>AllocationNumber</td><td>Int32</td><td>The allocation number.</td></tr>
</table>