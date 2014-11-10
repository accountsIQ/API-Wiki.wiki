`StockItems` are stored in location and sub-locations. This structure represents the quantity on hand in each location and sub-location, the reserved for sales or purchases quantities and the free and available stock. 

`Note:` 

The information is only accurate if the stock tracking is activated for all involved stock items, locations and sub-locations.
 
## StockItemLocationStatus

`StockItemLocationStatus members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>StockItemID</td><td>String</td><td>Get the identifier of the stock item whose quantities are returned.</td><td><ul></ul></td></tr>
<tr><td>LocationID</td><td>String</td><td>Get the ID of the location whose quantities are returned.</td><td><ul></ul></td></tr>
<tr><td>Location</td><td>String</td><td>Get the description of the location.</td><td><ul></ul></td></tr>
<tr><td>SubLocationID</td><td>String</td><td>Get the ID of the sub-location whose quantities are returned.</td><td><ul></ul></td></tr>
<tr><td>TrackQuantity</td><td>Boolean</td><td>True if the quantity is tracked for the triplet ( Stock Item, Location, Sub-Location ).</td><td><ul></ul></td></tr>
<tr><td>OnHandQuantity</td><td>Decimal</td><td>Get the current quantity of the given item in the place defined by the location and sub-location. This is the physical quantity currently in.</td><td><ul></ul></td></tr> 
<tr><td>ReservedForSale</td><td>Decimal</td><td>Get the current quantity of the given item which has been reserved from this location and sub-location to fullfill a customer order (before delivery).</td><td><ul></ul></td></tr> 
<tr><td>PurchasedButNotReceived</td><td>Decimal</td><td>Get the current quantity of the given item which has been promised for delivery from this location and sub-location from a supplier order (before delivery).</td><td><ul></ul></td></tr>
<tr><td>AvailableStock</td><td>Decimal</td><td>Get the current quantity of the given item from this location and sub-location which is currently available for sales. This is the on hand quantity that has not yet been promised for sale</td><td><ul></ul></td></tr>
<tr><td>FreeStock</td><td>Decimal</td><td>Get the current quantity of the given item from this location and sub-location which is currently available if all deliveries are successfully completed. This is the on hand quantity that has not yet been promised for sale plus the promised purchased quantity.</td><td><ul></ul></td></tr> 
</table>

## See Also

* [[GetStockItemLocationStatus]]