Presentation of the `OrderLine` data structure. `OrderLine` belongs to an `Order`. 

## OrderLine

`OrderLine members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>StockItemID</td><td>String</td><td>Get/Set the stock item used on the order line.</td>
<td><ul><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li><li>Must be upper case</li></ul></td></tr>
<tr><td>StockItemDescription</td><td>String</td><td>Get/Set the description of the stock item used on the line.</td>
<td><ul><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 500 characters</li></ul></td></tr> 
<tr><td>StockItemPrice</td><td>Decimal</td><td>Get/Set the price at which the stock item is being bought or sold on the current line.When the stock item price is recalculated, the actual price, net amount, tax amount and gross amount are recalculated</td>
<td><ul><li>Cannot be negative</li></ul></td></tr>
<tr><td>ActualPrice</td><td>Decimal</td><td>Get the actual price of the item, i.e. the price once discounted.</td>
<td><ul><li>Cannot be negative.</li></ul></td></tr>
<tr><td>CreationDate</td><td>DateTime</td><td>Get the creation date of the line.</td>
<td><ul><li>Must be a valid date.</li></ul></td></tr>
<tr><td>DeliveredQuantity</td><td>Decimal</td><td>Get the quantity that was already delivered from the order line.</td>
<td><ul><li>Cannot be negative.</li><li>Cannot be less than the invoiced quantity.</li></ul></td></tr>
<tr><td>DepartmentID</td><td>String</td><td>Get/Set the line department identifier. This is the BI Code</td>
<td><ul><li>Cannot be empty</li><li>Cannot be more than 50 characters long</li></ul></td></tr>
<tr><td>LocationID</td><td>String</td><td>Get/Set the location ID of by the stock item to be delivered in or out of. Can be obtain by calling [[GetStockItem]]</td>
<td><ul><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li></ul></td></tr> 
<tr><td>SublocationID</td><td>String</td><td>Get/Set the sub-location ID of the stock item to be delivered in or out of. Can be obtain by calling [[GetStockItem]]</td><td><ul><li>Cannot be null</li></ul></td></tr>
<tr><td>DiscountRate</td><td>Decimal</td><td>Get/Set the line discount rate. This is used to calculate the actual price of an item on a line.</td>
<td><ul><li>Cannot be negative</li><li>Cannot be >= 1</li></ul></td></tr>
<tr><td>InvoicedQuantity</td><td>Decimal</td><td>Get the quantity that was delivered and invoiced from the current order line.</td>
<td><ul><li>Cannot be negative</li></ul></td></tr>
<tr><td>GLAccountCode</td><td>String</td><td>Get/Set the nominal account code used during the line posting to the transaction table.</td>
<td><ul><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li></ul></td></tr> 
<tr><td>OpeningStockGLAccountCode</td><td>String</td><td>Get/Set the opening stock GL account code that will be used during the posting of the invoice to the transaction table.</td>
<td><ul><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li></ul></td></tr>
<tr><td>GrossAmount</td><td>Decimal</td><td>Get/Set the gross amount of the order line.</td>
<td><ul><li>Cannot be negative</li></ul></td></tr>  
<tr><td>NetAmount</td><td>Decimal</td><td>Get the net amount of the line.</td>
<td><ul><li>Cannot be negative</li></ul></td></tr>  
<tr><td>Notes</td><td>String</td><td>Get/Set the notes attached to the order.</td>
<td><ul><li>Cannot be more than 250 characters</li></ul></td></tr>  
<tr><td>Notes2</td><td>String</td><td>Get/Set the notes attached to the order.</td>
<td><ul><li>Cannot be more than 250 characters</li></ul></td></tr>  
<tr><td>OrderID</td><td>Int32</td><td>Get the reference of the order the line belongs to.</td>
<td><ul></ul></td></tr> 
<tr><td>OrderItemID</td><td>Int32</td><td>Get the unique identifier of the order line.</td>
<td><ul></ul></td></tr>  
<tr><td>OrderedQuantity</td><td>Decimal</td><td>Get/Set the ordered quantity.</td>
<td><ul><li>Cannot be 0 or negative</li><li>Cannot be below the delivered quantity</li></ul></td></tr>  
<tr><td>QuoteItemID</td><td>Nullable <br> Int32</td><td>Get the quote line unique identifier from which the current order line was created from, if the order was created by promoting a quote.</td>
<td><ul></ul></td></tr>    
<tr><td>StockItemCost</td><td>Decimal</td><td>Get/Set the stock item cost: used for average costing calculation, cost of sales postings and margin analysis.</td>
<td><ul><li>Cannot be negative</li></ul></td></tr> 
<tr><td>TaxAmount</td><td>Decimal</td><td>Get/Set the tax amount used on the line.</td>
<td><ul><li>Cannot be negative</li></ul></td></tr>
<tr><td>TaxCode</td><td>String</td><td>Get/Set the tax code used on the order line.</td>
<td><ul><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters</li></ul></td></tr>
<tr><td>TaxRate</td><td>Decimal</td><td>Get/Set the tax rate applied on the line.</td>
<td><ul><li>Cannot be negative</li></ul></td></tr> 
</table>

## See Also

* [[Order]]
* [[SaveOrderGetBackOrderID]]