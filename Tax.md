Tax codes are associated with a tax rate which is applied to the net amount of a transaction to obtain the VAT amount and gross amount.

## Tax

`Tax members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>Code</td><td>String</td><td>Get the tax code.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 10 characters long.</li><li>Must be upper case.</li></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the description of a tax code.</td><td><ul><li>Cannot be null.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr>
<tr><td>Rate</td><td>Decimal</td><td>Get/Set the tax rate associated with the tax code.</td><td><ul><li>Cannot be negative.</li><li>Cannot be more than a 100%.</li></ul></td></tr>
<tr><td>EuropeanCommunitySales</td><td>Boolean</td><td>Get/Set the flag indicating that the tax code is used on european community sales only. <br><br> This flag is used during the VAT return procedure to calculate INTRASTATs.
</td><td><ul></ul></td></tr>
<tr><td>EuropeanCommunityPurchases</td><td>Boolean</td><td>Get/Set the flag indicating that the tax code is used on european community purchases only. <br><br> This flag is used during the VAT return procedure to calculate INTRASTATs.</td><td><ul></ul></td></tr>