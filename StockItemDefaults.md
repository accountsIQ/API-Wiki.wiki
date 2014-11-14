Presentation of the `StockItemDefaults` data structure. `StockItem` defaults need to be set before new `StockItem` accounts can be created

## StockItemDefaults

`StockItemDefaults members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get the ID of the user who last updated the `StockItem` defaults.</td>
<td><ul></ul></td></tr>
<tr><td>ClosingStockGLAccountCode</td><td>String</td><td>Get/Set the default stock GL account code applied to new stock items. This and the `StockGLAccountCode` are used to create the Cost of sales movements.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr>
<tr><td>ClosingWorkInProgressGLAccountCode</td><td>String</td><td>Get/Set the default closing work in progress GL account code applied to new stock items.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr>
<tr><td>ItemGroupID</td><td>String</td><td>Get/Set the default item group ID applied to new stock items. This is used for reporting.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr>
<tr><td>ItemTypeID</td><td>String</td><td>Get/Set the default item type applied to new stock items. A type of "P" by defaults means product, "S" service.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr>
<tr><td>IsFranchise</td><td>Boolean</td><td>Get/Set the franchise applied to new stock items.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr>
<tr><td>LocationID</td><td>String</td><td>Get/Set the default location ID applied to new stock items.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr>
<tr><td>PurchasesGLAccountCode</td><td>String</td><td>Get/Set the default purchases GL account code applied to new stock items. This is where a GL movement will be created when a stock item is bought.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr>
<tr><td>SalesGLAccountCode</td><td>String</td><td>Get/Set the default purchases GL account code applied to new stock items. This is where a GL movement will be created when a stock item is bought.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr> 
<tr><td>StockGLAccountCode</td><td>String</td><td>Get/Set the default stock GL account code applied to new stock items. This and the ClosingStockGLAccountCode are used to create the Cost of sales movements.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr> 
<tr><td>SubLocationID</td><td>String</td><td>Get/Set the default sub-location ID applied to new stock items.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr> 
<tr><td>TaxID</td><td>String</td><td>Get/Set the default tax code applied to new stock items.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr>
<tr><td>UpdateOnHand</td><td>Boolean</td><td>Get/Set the update on hand applied to new stock items.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr> 
<tr><td>WorkInProgressGLAccountCode</td><td>String</td><td>Get/Set the default work in progress GL account code applied to new stock items.</td>
<td><ul><li>Cannot be empty.</li><li>Cannot be NULL.</li><li>Cannot be more than 50 characters.</li></ul></td></tr>
</table>