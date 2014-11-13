Represent a customer account in the accountsIQ system. 
## Customer
`Customer members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>AccountReferralID</td><td>String</td><td>Get/Set the supplier's referral identifier.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Address1</td><td>String</td><td>Get/Set the customer's first line of address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Address2</td><td>String</td><td>Get/Set the customer's second line of address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>AreaID</td><td>String</td><td>Get/Set the customer's area identifier.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get the identifier of the user who created the stock item.</td><td><ul></ul></td></tr></td></tr>
<tr><td>BankAccountCode</td><td>String</td><td>Get/Set the customer's bank account code. The list of bank accounts can be obtained by calling the [[GetBankList]] method.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>BankSortCode</td><td>String</td><td>Get/Set the customer's bank sort code.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>BankSwiftCode</td><td>String</td><td>Get/Set the customer's bank swift code.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>City</td><td>String</td><td>Get/Set the customer's city name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Code</td><td>String</td><td>Get the unique customer code in the system.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr></td></tr>    
<tr><td>Contact</td><td>String</td><td>Get/Set the customer's contact name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>    
<tr><td>ControlGLAccountCode</td><td>String</td><td>Get/Set the customer's control general ledger account code. The GL account codes can be obtained by calling the [[GetGLAccountList]] method. A pre-set value can also be used when creating a new customer using the [[GetNewCustomerFromDefaults]] method.</td><td><ul></ul></td></tr></td></tr>
<tr><td>ControlGLAccountCode</td><td>String</td><td>Get/Set the customer's control general ledger account code. The GL account codes can be obtained by calling the [[GetGLAccountList]] method. A pre-set value can also be used when creating a new customer using the [[GetNewCustomerFromDefaults]] method.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>Country</td><td>String</td><td>Get/Set the customer's country name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>CountryID</td><td>String</td><td>Get/Set the customer's country ID from the country list. This is not part of the customer's address and is only used for reporting.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>County_State</td><td>String</td><td>Get/Set the customer's county or state name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>CreationDate</td><td>DateTime</td><td>Get the date at which the stock item was created.</td><td><ul></ul></td></tr></td></tr>  
<tr><td>CreditLimit</td><td>Decimal</td><td>Get/Set the customer credit limit.</td><td><ul></ul></td></tr></td></tr>
<tr><td>CreditTermID</td><td>String</td><td>Get/Set the customer's credit term identifier. The list of credit terms identifier can be obtained by calling the [[GetCreditTermList]] method.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>CurrencyCode</td><td>String</td><td>Get/Set the customer's trading currency code.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DefaultTaxCode</td><td>String</td><td>Get/Set the customer's default tax code. It will be used if the Use account code checkbox is ticked in the front end.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DeliveryAddress1</td><td>String</td><td>Get/Set the customer's first line of delivery address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DeliveryAddress2</td><td>String</td><td>Get/Set the customer's second line of delivery address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>DeliveryCity</td><td>String</td><td>Get/Set the customer's delivery city name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>DeliveryContact</td><td>String</td><td>Get/Set the customer's delivery contact name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>DeliveryCountry</td><td>String</td><td>Get/Set the customer's delivery country name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>DeliveryCounty_State</td><td>String</td><td>Get/Set the customer's delivery county or state name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>DeliveryFax</td><td>String</td><td>Get/Set the customer's delivery fax number.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>   
<tr><td>DeliveryName</td><td>String</td><td>Get/Set the customer's delivery name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>   
<tr><td>DeliveryPhone</td><td>String</td><td>Get/Set the customer's delivery phone number.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>    
<tr><td>DeliveryPostCode</td><td>String</td><td>Get/Set the customer's delivery post code.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>DeliveryRouteID</td><td>String</td><td>Get/Set the customer's delivery route identifier.</td><td><ul><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr></td></tr>
<tr><td>DepartmentID</td><td>String</td><td>Get/Set the customer's default department or tracking code identifier. This is used to tag transactions entered on the customer. This can be overwritten in the transaction entry screens.</td><td><ul><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr></td></tr>  
<tr><td>DiscountRate</td><td>Decimal</td><td> Get/Set the customer's default discount rate.</td><td><ul><li>Cannot be negative.</li><li>Is expressed in percents and as such cannot be >= 1.</li></ul></td></tr></td></tr>
<tr><td>EDICentralID</td><td>String</td><td>Get/Set the customer's central EDI identifier.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Email</td><td>String</td><td>Get/Set the customer's email address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Fax</td><td>String</td><td>Get/Set the customer's fax number.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>GroupID</td><td>String</td><td>Get/Set the customer's group identifier.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>HeadOfficeAccountID</td><td>String</td><td>Get/Set the customer head office account ID. If this is set, the customer must be a branch of the specified head office account.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Hold</td><td>Int16</td><td>Get/Set the customer on hold status: <li>0: not on hold</li><li>1: on hold for orders</li><li>2: on hold for orders and deliveries</li></td><td><ul></ul></td></tr></td></tr>
<tr><td>InternationalBankAccountNumber</td><td>String</td><td>Get/Set the customer's bank IBAN.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>IsActive</td><td>Boolean</td><td>Get/Set a flag indicating whether the customer is active or not.</td><td><ul></ul></td></tr></td></tr>
<tr><td>IsFranchise</td><td>Boolean</td><td>Get/Set a flag indicating if the customer is a franchisee or not. This is only used for franchisee/ franchisor order to quote synchronisation.</td><td><ul></ul></td></tr></td></tr>
<tr><td>IsHeadOffice</td><td>Boolean</td><td>Get/Set a flag indicating whether the customer is a head office account. If set, the customer is then eligible to be selected by a branch as its head office.</td><td><ul></ul></td></tr></td></tr> 
<tr><td>LedgerType</td><td>LedgerType</td><td>Get the LedgerType of the customer. For a customer this is always "Sales".</td><td><ul></ul></td></tr></td></tr> 
<tr><td>MobilePhone</td><td>String</td><td>Get/Set the customer's mobile phone number.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>   
<tr><td>Name</td><td>String</td><td>Get/Set the customer's name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>    
<tr><td>Notes</td><td>String</td><td>Get/Set notes associated with the customer.</td><td><ul><li>Cannot be longer than 4000 characters long.</li></ul></td></tr></td></tr>    
<tr><td>PaymentMethodID</td><td>String</td><td>Get/Set the customer's payment method identifier.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>Phone</td><td>String</td><td>Get/Set the customer's phone number.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>   
<tr><td>PostCode</td><td>String</td><td>Get/Set the customer's post code.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>   
<tr><td>PriceCategoryID</td><td>String</td><td>Get/Set the customer's price category identifier. This will determine which set of prices apply to the customer on a stock item.</td><td><ul><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr></td></tr> 
<tr><td>PriceListID</td><td>String</td><td>Get/Set the customer's price list identifier. This applies special pricing per customer based on quantity range and dates.</td><td><ul><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr></td></tr>  
<tr><td>PriorityID</td><td>String</td><td>Get/Set the customer's priority identifier.</td><td><ul><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr></td></tr>
<tr><td>RegionID</td><td>String</td><td>Get/Set the customer's region identifier.</td><td><ul><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr></td></tr>   
<tr><td>ShipViaID</td><td>String</td><td>Get/Set the customer's shipping via identifier.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>UseAccountTaxCode</td><td>Boolean</td><td>Get/Set a flag indicating whether the customer default tax code will be used over item tax codes when creating new invoices/orders/quotes from the front end.</td><td><ul></ul></td></tr></td></tr>  
<tr><td>UseHeadOffice</td><td>Boolean</td><td>Get/Set a flag indicating whether the customer uses the head office capabilities or not.</td><td><ul></ul></td></tr></td></tr>   
<tr><td>VATExemptReference</td><td>String</td><td>Get/Set the customer's tax exemption reference number.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>    
<tr><td>VATRegistrationNumber</td><td>String</td><td>Get/Set the customer's Tax registration number.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>WebAddress</td><td>String</td><td>Get/Set the customer's web site address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
</table>