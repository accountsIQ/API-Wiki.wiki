Ledger journals .

## GeneralJournal

`GeneralJournal members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>

<tr><td>AccountCode</td><td>String</td><td>The code of the account the journal will be posted to.</td></tr>

<tr><td>ExchangeRate</td><td>integer</td><td>Exchange rate of the bank account linked to the account the journal is being posted to.</td></tr>

<tr><td>ExternalReference</td><td>string</td><td>Get/Set the external reference.</td></tr>

<tr><td>JournalNumber</td><td>string</td><td>Get/Set the journal internal reference.</td></tr>

<tr><td>TransactionDate</td><td>DateTime</td><td>Get/Set the journal transaction date. The period date will be calculated based on the transaction date and the status of the involved periods.</td></tr>


<tr><td>Lines</td><td>[[WSLedgerJournalLine]][]</td><td>The jounral lines linked to this journal entry.</td></tr>

</table>

## See 
* [[PostPurchasesCreditJournal]]
* [[PostPurchasesCreditJournalGetBackTransactionID]]
* [[WSLedgerJournalLine]]