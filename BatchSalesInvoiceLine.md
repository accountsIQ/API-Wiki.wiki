Structure of a batch sales invoice line. Each batch sales invoice can have several lines.

## BatchSalesInvoiceLine

`BatchSalesInvoiceLine members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the line description.</td>
<td><ul><li>Cannot be null.</li><li>Cannot be longer than 500 characters long.</li></ul></td></tr>
<tr><td>DepartmentID</td><td>String</td><td>Get/Set the line department ID.</td>
<td><ul><li>Can be null.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr>
<tr><td>GLAccountCode</td><td>String</td><td>Get/Set GL account code that the Net posting line will hit.</td> 
<td><ul><li>Cannot be null or empty.</li><li>Must be upper case.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr>
<tr><td>NetAmount</td><td>Decimal</td><td>Get/Set the net amount of the line.</td>  
<td><ul><li>Cannot be negative.</li> 
<tr><td>TaxCode</td><td>String</td><td>Get/Set the tax code that will be applied to the line.</td>  
<td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li> 
<tr><td>TaxRate</td><td>Decimal</td><td>Get/Set the line tax rate. The tax rate is independent from the tax code.</td>
<td><ul><li>Cannot be negative.</li><li>Cannot be more than 1 (i.e. 100%). 
</li></li>
</table>