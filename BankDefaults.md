Presentation of the `BankDefaults` data structure. Bank defaults need to be set before new banks can be created

## BankDefaults

`BankDefaults members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>CurrencyCode</td><td>String</td><td>Get/Set default currency for new banks.</td><td><ul><li>Cannot be more than 50 characters</li><li>Cannot be empty</li><li>Cannot be NULL</li></ul></td></tr>
<tr><td>GLCategoryID</td><td>String</td><td>Get/Set default currency for new banks. This will affect how bank balances will be reported on in P&L and Balance sheet reports.</td><td><ul><li>Cannot be more than 50 characters.</li><li>Cannot be empty</li><li>Cannot be NULL.</ul></td></tr>
<tr><td>GLCategoryID</td><td>String</td><td>Get/Set default currency for new banks. This will affect how bank balances will be reported on in P&L and Balance sheet reports.</td><td><ul><li>Cannot be more than 50 characters.</li><li>Cannot be empty</li><li>Cannot be NULL.</ul></td></tr>
<tr><td>GLSubCategoryID</td><td>String</td><td>Get/Set default currency for new banks. This will affect how bank balances will be reported on in P&L and Balance sheet reports.</td><td><ul><li>Cannot be more than 50 characters.</li><li>Cannot be empty</li><li>Cannot be NULL.</ul></td></tr>
<tr><td>TaxID</td><td>String</td><td>Get/Set the default tax code applied to new banks.</td><td><ul><li>Cannot be more than 50 characters.</li><li>Cannot be empty</li><li>Cannot be NULL.</ul></td></tr>
 
