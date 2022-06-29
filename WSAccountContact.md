This structure represents the Customer or Supplier available contact information.

## WSAccountContact

`WSAccountContact members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>FullName</td><td>String</td><td>Full Name of the contact</td></tr>
<tr><td>Note</td><td>String</td><td>Any Note added to this contact</td></tr>
<tr><td>JobTitle</td><td>String</td><td>Main Job Title for this contact</td></tr>
<tr><td>Phone</td><td>String</td><td>Phone line number of this contact</td></tr>
<tr><td>Email</td><td>String</td><td>Email Address added to this contact</td></tr>
<tr><td>IsPrimary</td><td>Boolean</td><td>Flag indicating this is the Primary contact for this account. There's only one per Supplier or Customer account</td></tr>
<tr><td>AuthorUserID</td><td>String</td><td>System User who created this contact record./td></tr>
<tr><td>CreationDate</td><td>DateTime</td><td>Creation date of when this contact was created.</td></tr>CreationDate
</table>

## See Also

[[GetCustomerContacts]]  
[[GetSupplierContacts]]