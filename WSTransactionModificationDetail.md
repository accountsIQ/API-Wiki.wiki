This structure represents a transaction line.

## WSTransactionModificationDetail

`WSTransactionModificationDetail members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>GLAccountCode</td><td>String</td><td>The GL Account code whose balance is going to change due to the transaction line.</td></tr>
<tr><td>IsControlLine</td><td>Boolean</td><td>True for a line on the debtors or creditors control of a sales or purchases transaction.</td></tr>
<tr><td>IsTaxLine</td><td>Boolean</td><td>True for a line on sales or purchases tax control account of a sales or purchases transaction.</td></tr>
<tr><td>IsStockLine</td><td>Boolean</td><td>True for a line on the stock opening/closing control account of a sales or purchases transaction.</td></tr>
<tr><td>Amount</td><td>Decimal</td><td>Amount of the transaction line. Positive for an increase in balance and negative for a decrease. It is expressed in the currency of the transaction line.</td></tr>
<tr><td>BCAmount</td><td>Decimal</td><td>Amount of the transaction line. Positive for an increase in balance and negative for a decrease. It is expressed in the currency of the system.</td></tr>
<tr><td>TaxID</td><td>String</td><td>This can be null. If not, it contains the ID of a tax code linked to the current transaction line then this informs on the tax code and rate being applied.</td></tr>
<tr><td>DepartmentID</td><td>String</td><td>This can be null. If not, it contains the department ID that has been linked with the movement. It is used for reporting purposes.</td></tr>
<tr><td>FieldChanged</td><td>String</td><td>Field that was modified.</td></tr>
<tr><td>BeforeValue</td><td>String</td><td>Value before the modification was saved.</td></tr>
<tr><td>AfterValue</td><td>String</td><td>Value after the modification was saved.</td></tr>
<tr><td>UserID</td><td>String</td><td>User that modified the transaction.</td></tr>
<tr><td>ModificationDate</td><td>DateTime</td><td>Date when the transaction was modified.</td></tr>
</table>
