It represents a general ledger account in the accountsIQ system. It is used by all posting and transaction creating functions. 

## GL Account

`GLAccount members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>GLAccountCode</td><td>String</td><td>Get the unique general ledger account identifier.</td><td><li>Cannot be null or empty.</li><li>Cannot be more than 50 characters long</li></td></tr>
<tr><td>GLAccountName</td><td>String</td><td>Get/Set the general ledger account name or description.</td><td><li>Cannot be null or empty.</li><li>Cannot be more than 50 characters long</li></td></tr>
<tr><td>GLGroupID</td><td>String</td><td>Get/Set the identifier of the general ledger group the account belongs to.</td><td><li>It is not mandatory.</li><li>Cannot be empty.</li><li>Cannot be more than 50 characters long</li></td></tr>
<tr><td>GLTypeID</td><td>GLType</td><td>Get the account type of the general ledger account. <br> Possible values are:<br> <ul><li>Posting</li><li>Control</li><li>Bank</li><li>VAT</li></ul></td><td></td></tr> 
<tr><td>CurrencyCode</td><td>String</td><td>Get the currency used by the general ledger account. Can only be the system's base currency code.</td><td></td></tr>
<tr><td>TaxID</td><td>String</td><td>Get/Set the default VAT account code applied to transaction hitting this general ledger account.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be more than 50 characters long</li></ul></td></tr></td></tr>
<tr><td>GLCategoryID</td><td>String</td><td>Get/Set the general ledger category unique identifier.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be more than 50 characters long</li></ul></td></tr></td></tr>   
<tr><td>GLSubCategoryID</td><td>String</td><td>Get/Set the general ledger sub-category unique identifier.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be more than 50 characters long</li></ul></td></tr></td></tr>    
<tr><td>Notes</td><td>String</td><td>Get/Set user notes on the account.</td><td><ul><li>Cannot be longer than 250 characters long.</li></ul></td></tr></td></tr>
<tr><td>UserID</td><td>String</td><td>Get the user identifier of the account's creator.</td><td><ul><li>Cannot be longer than 8 characters long.</li></ul></td></tr></td></tr>   
<tr><td>ReferenceGLAccountCode</td><td>String</td><td>Get/Set an account as being the reference GL account for the current account. Not mandatory.</td><td><ul><li>Cannot be null.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>DepartmentID</td><td>String</td><td>Get/Set a default department for all transaction hitting the general ledger account. Not mandatory.</td><td><ul><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></td></tr>  
<tr><td>ParentGLAccountCode</td><td>String</td><td>Get/Set a general account code as being the parent of the current account. Used with statistics. Not mandatory.</td><td><ul><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></td></tr>  
<tr><td>Departmental</td><td>Boolean</td><td>Get/Set a flag indicating whether the general ledger account is departmental or not. <br><br> If it is, all transactions hitting the account must carry a valid department identifier.</td><td><ul></td></tr>
</table>