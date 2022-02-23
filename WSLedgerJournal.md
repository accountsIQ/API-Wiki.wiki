Ledger journals .

## GeneralJournal

`GeneralJournal members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th><th>Constraints</th></tr>

<tr><td>ExternalReference</td><td>String</td><td>Get/Set the journal external reference.</td><td><li>Cannot be null or empty.<li>Cannot be longer than 50 characters</ul></td></tr>

<tr><td>InternalReference</td><td>String</td><td>Get/Set the journal internal reference.</td><td><li>Cannot be null or empty.<li>Cannot be longer than 50 characters</ul></td></tr>

<tr><td>Lines</td><td>[[GeneralJournalLine]][]</td><td>Get/Set the journal internal reference.</td><td><li>The sum of all line amounts must be 0.</ul></td></tr>

<tr><td>TransactionDate</td><td>DateTime</td><td>Get/Set the journal transaction date. The period date will be calculated based on the transaction date and the status of the involved periods.</td><td></ul></td></tr>

</table>General journals are transaction free to create movements between most general ledger account and this independantly from any customer or supplier.

## GeneralJournal

`GeneralJournal members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th><th>Constraints</th></tr>

<tr><td>AccountCode</td><td>String</td><td>Get/Set the journal external reference.</td><td><li>Cannot be null or empty.<li>Cannot be longer than 50 characters</ul></td></tr>

<tr><td>ExchangeRate</td><td>String</td><td>Get/Set the journal internal reference.</td><td><li>Cannot be null or empty.<li>Cannot be longer than 50 characters</ul></td></tr>

<tr><td>ExternalReference</td><td>[[WSLedgerJournalLine]][]</td><td>Get/Set the journal internal reference.</td><td><li>The sum of all line amounts must be 0.</ul></td></tr>v

<tr><td>JournalNumber</td><td>[[WSLedgerJournalLine]][]</td><td>Get/Set the journal internal reference.</td><td><li>The sum of all line amounts must be 0.</ul></td></tr>

<tr><td>TransactionDate</td><td>DateTime</td><td>Get/Set the journal transaction date. The period date will be calculated based on the transaction date and the status of the involved periods.</td><td></ul></td></tr>


<tr><td>JournalNumber</td><td>[[WSLedgerJournalLine]][]</td><td>Get/Set the journal internal reference.</td><td><li>The sum of all line amounts must be 0.</ul></td></tr>

</table>

## See 
* [[PostPurchasesCreditJournal]]
* [[PostPurchasesCreditJournalGetBackTransactionID]]v
* [[WSLedgerJournalLine]]