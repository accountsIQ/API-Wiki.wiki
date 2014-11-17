Presentation of the `StockItem` data structures. `StockItems` are used by product documents. 

## Order

`Order members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>Active</td><td>Boolean</td><td>Get/Set the active flag on the stock item. If a stock item is inactive it will not appear anymore on any stock listing and will not be available for use in product documents.</td><td></td></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get the identifier of the user who created the stock item.</td><td></td></tr>
<tr><td>AverageCost</td><td>Decimal</td><td>Get the item average cost.</td><td><li>Cannot be negative</li></td></tr>
<tr><td>ClosingStockGLAccountCode</td><td>String</td><td>Get/Set the GL account code to use to post the closing stock movement during invoice posting.</td><td><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li><li>Must be a Posting type account</li></td></tr>
<tr><td>ClosingWorkInProgressGLAccountCode</td><td>String</td><td>Get/Set the GL account code to post the closing work in progress stock movement to during invoice posting.</td><td><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li><li>Must be a Posting type account</li></td></tr>  
<tr><td>CreationDate</td><td>DateTime</td><td>Get the date at which the stock item was created.</td><td></td></tr>  
<tr><td>DefaultLocationID</td><td>String</td><td>Get/Set the default location for the stock item to be delivered in or out of.</td><td><li>Cannot be more than 50 characters long</li></td></tr>
<tr><td>DefaultPurchasesGLAccountCode</td><td>String</td><td>Get/Set the default purchases nominal account to use during invoice posting.</td><td><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li><li>Must be a Posting type account</li></td></tr>
<tr><td>DefaultSalesGLAccountCode</td><td>String</td><td>Get/Set the default GL account code to use as a nominal account during invoice posting.</td><td><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li><li>Must be a Posting type account</li></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the stock item description.</td><td><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 250 characters</li></td></tr>
<tr><td>ItemGroupID</td><td>String</td><td>Get/Set the item group unique identifier.</td><td><li>Cannot be more than 50 characters long</li></td></tr>
<tr><td>ItemPrice</td><td>Decimal</td><td>Get/Set the standard item price.</td><td><li>Cannot be negative</li></td></tr> 
<tr><td>ItemPrice2</td><td>Decimal</td><td>Get/Set the item price for price category 2.</td><td><li>Cannot be negative</li></td></tr>
<tr><td>ItemPrice3</td><td>Decimal</td><td>Get/Set the item price for price category 3.</td><td><li>Cannot be negative</li></td></tr> 
<tr><td>ItemPrice4</td><td>Decimal</td><td>Get/Set the item price for price category 4.</td><td><li>Cannot be negative</li></td></tr> 
<tr><td>ItemPrice5</td><td>Decimal</td><td>Get/Set the item price for price category 5.</td><td><li>Cannot be negative</li></td></tr> 
<tr><td>ItemPrice6</td><td>Decimal</td><td>Get/Set the item price for price category 6.</td><td><li>Cannot be negative</li></td></tr> 
<tr><td>ItemPrice7</td><td>Decimal</td><td>Get/Set the item price for price category 7.</td><td><li>Cannot be negative</li></td></tr> 
<tr><td>ItemPrice8</td><td>Decimal</td><td>Get/Set the item price for price category 8.</td><td><li>Cannot be negative</li></td></tr> 
<tr><td>ItemSubGroupID</td><td>String</td><td>Get/Set the item sub-group unique identifier.</td><td><li>Cannot be more than 50 characters long</li></td></tr> 
<tr><td>ItemTypeID</td><td>String</td><td>Get/Set the item type: S for Service, P for Product.</td><td><li>Cannot be null</li><li>Cannot be empty</li></td></tr> 
<tr><td>OpeningStockGLAccountCode</td><td>String</td><td>Get/Set the GL account code to use to post the opening stock movement during invoice posting.</td><td><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li><li>Must be a Posting type account</li></td></tr> 
<tr><td>OpeningWorkInProgressGLAccountCode</td><td>String</td><td>Get/Set the work in progress account to post the stock movement to during invoice posting.</td><td><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li><li>Must be a Posting type account</li></td></tr> 
<tr><td>LastCost</td><td>Decimal</td><td>Get the last cost at which the stock item was bought.</td><td></td></tr>  
<tr><td>LastPurchaseDate</td><td>DateTime</td><td>Get the last date at which the stock item was purchased.</td><td></td></tr> 
<tr><td>LastSoldDate</td><td>DateTime</td><td>Get the last date at which the stock item was sold.</td><td></td></tr> 
<tr><td>Margin</td><td>Decimal</td><td>Get/Set the margin that must be made on the stock item. The value is in percentage: for a 10% margin, the value would be 0.1</td><td><li>Cannot be negative</li></td></tr> 
<tr><td>ReOrderLevel</td><td>Decimal</td><td>Get/Set the re-order on hand quantity threshold below which the stock item will appear on the re-order level report.</td><td></td></tr> 
<tr><td>StockItemID</td><td>String</td><td>Get the stock item unique identifier.</td><td><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters long</li></td></tr> 
<tr><td>TaxCode</td><td>String</td><td>Get/Set the default tax code to use with the stock item.</td><td><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters long</li></td></tr> 
<tr><td>UniversalResourceNumber</td><td>String</td><td>Get/Set the stock item universal resource number.</td><td><li>Cannot be more than 50 characters long</li></td></tr>   
<tr><td>UpdateOnHand</td><td>Boolean</td><td>Get/Set a flag indicating whether the system should keep track of how many stock items are on hand at all type or should ignore the stock movements on this item. If the flag is not set, no stock postings take place on the transaction table.</td><td></td></tr>   
<tr><td>UseMarginWarning</td><td>Boolean</td><td>Get/Set a flag indicating whether the user will be warned when trying to sell a product at a price which leads to a margin below the Margin setup for the stock item.</td><td></td></tr>   
</table>