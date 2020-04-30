A `Project` is the main unit of work in the Project Ledger. It is linked to a Customer and BI Code on AccountsIQ. Timesheets, Activities, Expenses and Outlays are added against a Project too. Depending on its billing type, you can create invoices and have them transfered to AccountsIQ as Sales Invoices. Last but not least, the whole WIP (Work in Progress) listing works off Projects information on the system.

## Project members
<table>
<tr><th>Name </th><th>Type</th><th>Mandatory</th><th>Description</th><th>Constraints</th></tr>
<tr><td>ProjectCode</td><td>String</td><td>Yes</td><td>This is the unique identifier of a project within the system.</td><td><ul><li>Must be unique</li></ul></td></tr>
</table>
