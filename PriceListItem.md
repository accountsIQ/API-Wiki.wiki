A price list item specifies the customer to which the special pricing applies, the date range for which it is valid and the quantity range for which it is valid. It can specify either a discount rate or a fixed rebate. 

## PriceListItem
`PriceListItem members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>AccountID</td><td>String</td><td>Get/Set the customer account identifier for which the item is applicable.</td><td><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></td></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get the identifier of the user who created the price list item.</td><td></td></tr>
<tr><td>CreationDate</td><td>DateTime</td><td>Get the date at which the item was created.</td><td></td></tr>
<tr><td>DateRangeEnd</td><td>DateTime</td><td>Get/Set the end of the date range during which the special price is applicable</td><td></td></tr>
<tr><td>DateRangeStart</td><td>DateTime</td><td>Get/Set the start of the date range during which the special price is applicable</td><td></td></tr>
<tr><td>DiscountRate</td><td>Decimal</td><td>Get/Set the discount rate applicable.</td><td><li>Must be >= 0</li><li>This is expressed in percents and as such cannot be >= 1</li></td></tr>
<tr><td>ItemPrice</td><td>Decimal</td><td>Get/Set the item price applicable.</td><td></td></tr>
<tr><td>IsActive</td><td>Boolean</td><td>Get/Set a flag indicating whether the entry is active and applicable or not.</td><td></td></tr>
<tr><td>LastModifiedDate</td><td>DateTime</td><td>Get the date at which the entry was last modified.</td><td></td></tr>
<tr><td>PriceListItemID</td><td>String</td><td>Get the price list item identifier.</td><td><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></td></tr>
<tr><td>StockItemID</td><td>String</td><td>Get/Set the stock item identifier for which the special pricing is applicable</td><td><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></td></tr> 
<tr><td>QuantityFrom</td><td>Decimal</td><td>Get/Set the lower bound of the quantity range for which the special pricing is available.</td><td></td></tr> 
</table>