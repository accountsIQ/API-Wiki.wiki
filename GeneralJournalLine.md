General journal lines are constituent of a [[GeneralJournal]]. A journal line specify how much money is entering or leaving a general ledger account. 

## GeneralJournalLine

`GeneralJournalLine members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Constraints&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th></tr>
<tr><td>Amount</td><td>Decimal</td><td>Get/Set the amount to debit or credit from the general ledger account. If the amount field is positive this is a debit, if it is negative this is a credit.</td><td><ul><li>Must be >= 0</li></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set journal line description</td><td><ul><li>Cannot be longer than 500 characters long.</li><li>Cannot be null or empty.</li></ul></td></tr>
</table>

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Constraints&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th></tr>
<tr><td>DepartmentID</td><td>String</td><td>Get/Set department (tracking code) associated with the journal line</td><td><ul><li>Can be null. Cannot be empty.</li><li>Must be a valid department ID: it must already exist in the list of departments created in the company</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case</li></ul></td></tr>
<tr><td>GLAccountCode</td><td>String</td><td>Get/Set the general ledger account modified by the journal line</td><td><ul><li>Cannot be longer than 50 characters long.</li><li>Cannot be null or empty.</li><li>Must be upper case</li></ul></td></tr> 
