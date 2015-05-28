General journal lines are constituent of a [[GeneralJournal]]. A journal line specify how much money is entering or leaving a general ledger account. 

## GeneralJournalLine

`GeneralJournalLine members`

| Name | Type | Description | Constraints |
| ---- | ---- | ----------- | ----------- |
| Amount | Decimal | Get/Set the amount to debit or credit from the general ledger account.<br />If the amount field is positive this is a debit, if it is negative this is a credit. | <ul><li>Must be >= 0</li></ul> |
| DepartmentID | String | Get/Set department (tracking code) associated with the journal line | <ul><li>Can be null. Cannot be empty.</li><li>Must be a valid department ID: it must already exist in the list of departments created in the company</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case</li></ul> |
| Description | String | Get/Set journal line description | <ul><li>Cannot be longer than 500 characters long.</li><li>Cannot be null or empty.</li></ul> |
| GLAccountCode | String | Get/Set the general ledger account modified by the journal line | <ul><li>Cannot be longer than 50 characters long.</li><li>Cannot be null or empty.</li><li>Must be upper case</li><li>Must be a valid GL account code (i.e. must exist in the company)</li></ul> |
