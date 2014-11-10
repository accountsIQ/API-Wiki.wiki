A price list is used to create special pricing for some customers. The prices can be adapted by date and by range of quantity invoiced.

## PriceList

`PriceList members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get identifier of the user who created the price list.</td><td><ul></ul></td></tr>
<tr><td>CreationDate</td><td>DateTime</td><td>Get the price list creation date.</td><td><ul></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the description of a price list.</td><td><ul><li>Cannot be null.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr>
<tr><td>Items</td><td>PriceListItem[]</td><td>Get/Set the list of price list items.</td><td><ul></ul></td></tr>
<tr><td>PriceListID</td><td>String</td><td>Get the price list identifier.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr>
