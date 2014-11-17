Presentation of the GLDefaults data structure. GL defaults need to be set before new GL accounts can be created

## GLDefaults

`GLDefaults members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get the ID of the user who last updated the GL defaults.</td><td><ul></ul></td></tr></td></tr>
<tr><td>DepartmentID</td><td>String</td><td>Get/Set default Department ID for new GLs.</td><td><ul><li>Cannot be more than 50 characters.</li><li>Cannot be empty.</li><li>Cannot be NULL.</li></ul></td></tr></td></tr>
<tr><td>GLCategoryID</td><td>String</td><td>Get/Set default GL category ID for new GLs. This will affect how GL balances will be reported on in P&L and Balance sheet reports.</td><td><ul><li>Cannot be more than 50 characters.</li><li>Cannot be empty.</li><li>Cannot be NULL.</li></ul></td></tr></td></tr>
<tr><td>GLGroupID</td><td>String</td><td>Get/Set default GL Group ID for new GLs.</td><td><ul><li>Cannot be more than 50 characters.</li><li>Cannot be empty.</li><li>Cannot be NULL.</li></ul></td></tr></td></tr>
<tr><td>GLSubCategoryID</td><td>String</td><td>Get/Set default GL sub-category ID for new GLs. This will affect how GL balances will be reported on in P&L and Balance sheet reports.</td><td><ul><li>Cannot be more than 50 characters.</li><li>Cannot be empty.</li><li>Cannot be NULL.</li></ul></td></tr></td></tr>
<tr><td>TaxID</td><td>String</td><td>Get/Set the default tax code applied to new GLs.</td><td><ul><li>Cannot be more than 50 characters.</li><li>Cannot be empty.</li><li>Cannot be NULL.</li></ul></td></tr></td></tr>
</table>