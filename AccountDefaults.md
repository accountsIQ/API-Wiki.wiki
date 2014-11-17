Presentation of the `AccountDefaults` data structure. The corresponding `customer/supplier` defaults need to be set before new `customer/supplier` can be created.

## AccountDefaults

`AccountDefaults members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>AccountGroupID</td><td>String</td><td>Get/Set default account group ID.</td><td><li>Cannot be more than 50 characters</td></tr>
<tr><td>AreaID </td><td>String</td><td>Get/Set default account area ID.</td><td><li>Cannot be more than 50 characters.</td></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get ID of the user who updated the defaults</td><td></td></tr>
<tr><td>BankGLAccountCode </td><td>String</td><td>Get/Set default bank account code for new accounts.</td><td><ul><li>Cannot be more than 50 characters</li><li>Cannot be empty</li><li>Cannot be NULL</li></ul></td></tr>
<tr><td>ControlGLAccountCode </td><td>String</td><td>Get/Set default control account code for new accounts.</td><td><ul><li>Cannot be more than 50 characters</li><li>Cannot be empty</li><li>Cannot be NULL</li></ul></td></tr>
<tr><td>CreditTermID </td><td>String</td><td>Get/Set default credit term for new accounts.<td><ul><li>Cannot be more than 50 characters</li><li>Cannot be empty</li><li>Cannot be NULL</li></ul></td></tr>
<tr><td>CurrencyCode </td><td>String</td><td>Get/Set default currency for new accounts.<td><ul><li>Cannot be more than 50 characters</li><li>Cannot be empty</li><li>Cannot be NULL</li></ul></td></tr>
<tr><td>DeliveryRouteID </td><td>String</td><td>Get/Set default delivery route for new accounts.<td><ul><li>Cannot be more than 50 characters</li></ul></td></tr>
<tr><td>GLAccountCode </td><td>String</td><td>Get/Set default GL account code for new accounts.<td><ul><li>Cannot be more than 50 characters</li><li>Cannot be empty</li><li>Cannot be NULL</li></ul></td></tr>
<tr><td>DiscountRate </td><td>Decimal</td><td>Get/Set default discount rate for new accounts.<td><ul><li>Cannot be less than 0.</li><li>Cannot be more than 1.</li></ul></td></tr>
<tr><td>IsFranchise </td><td>[[Boolean]]</td><td>Get/Set whether the new accounts are considered as franchise or not.</td><td></td></tr>
<tr><td>LedgerType </td><td>LedgerType</td><td>Get/Set account defaults ledger type. Account defaults can be for Customers (LedgerType.Sales) or Suppliers (LedgerType.Purchases)</td><td></td></tr>
<tr><td>PaymentMethodID </td><td>String</td><td>Get/Set default payment method for new accounts.<td><ul><li>Cannot be more than 50 characters</li></ul></td></tr>
<tr><td>PriceCateogryID </td><td>String</td><td>Get/Set default price category for new accounts.<td><ul><li>Cannot be more than 50 characters</li></ul></td></tr>
<tr><td>PriorityID </td><td>String</td><td>Get/Set default priority for new accounts.<td><ul><li>Cannot be more than 50 characters</li></ul></td></tr>
<tr><td>RegionID </td><td>String</td><td>Get/Set default region for new accounts.<td><ul><li>Cannot be more than 50 characters</li></ul></td></tr>
<tr><td>ShipViaID </td><td>String</td><td>Get/Set default ship via for new accounts.<td><ul><li>Cannot be more than 50 characters</li></ul></td></tr>
<tr><td>TaxID </td><td>String</td><td>Get/Set default tax code for new accounts.<td><ul><li>Cannot be more than 50 characters</li><li>Cannot be empty</li><li>Cannot be NULL</li></ul></td></tr>
<tr><td>UseAccountTax </td><td>[[Boolean]]</td><td>Get/Set whether the new accounts default their UseAccountTax property to true or false.</td><td></td></tr>
</table>