Represent a supplier account in the accountsIQ system. 

## Supplier

`supplier members`

• cannot be negative

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>AccountID</td><td>Int32</td><td>Get the account unique ID</td><td></td><ul></ul></td></tr>
<tr><td>AccountReferralID</td><td>String</td><td>Get/Set the supplier's referral identifier.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Address1</td><td>String</td><td>Get/Set the supplier's first line of address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Address2</td><td>String</td><td>Get/Set the supplier's second line of address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>AreaID</td><td>String</td><td>Get/Set the supplier's area identifier.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get the identifier of the user who created the stock item.</td><td><ul></ul></td></tr></td></tr>
<tr><td>BankAccountCode</td><td>String</td><td>Get/Set the supplier's bank account code. The list of bank accounts can be obtained by calling the [[GetBankList]] method.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>BankSortCode</td><td>String</td><td>Get/Set the supplier's bank sort code.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>BankSwiftCode</td><td>String</td><td>Get/Set the supplier's bank swift code.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>City</td><td>String</td><td>Get/Set the supplier's city name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Code</td><td>String</td><td>Get the unique supplier code in the system.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr></td></tr>
<tr><td>Contact</td><td>String</td><td>Get/Set the supplier's contact name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>ControlGLAccountCode</td><td>String</td><td>Get/Set the supplier's control general ledger account code.  The GL account codes can be obtained by calling the [[GetGLAccountList]] method. A pre-set value can also be used when creating a new supplier using the [[GetNewSupplierFromDefaults]] method.</td><td><ul><li>Cannot be NULL</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Country</td><td>String</td><td>Get/Set the supplier's country name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>CountryID</td><td>String</td><td>Get/Set the supplier's country ID from the country list. This is not part of the supplier's address and is only used for reporting.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>County_State</td><td>String</td><td>Get/Set the supplier's county or state name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>CreationDate</td><td>DateTime</td><td>Get the date at which the stock item was created.</td><td><ul></ul></td></tr></td></tr>
<tr><td>CreditLimit</td><td>Decimal</td><td>Get/Set the supplier credit limit.</td><td><ul></ul></td></tr></td></tr>
<tr><td>CreditTermID</td><td>String</td><td>Get/Set the supplier's credit term identifier. The list of credit terms identifier can be obtained by calling the [[GetCreditTermList]] method.</td><td><ul><li>Cannot be NULL.
</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>CurrencyCode</td><td>String</td><td>Get/Set the supplier's trading currency code.</td><td><ul><li>Cannot be NULL.
</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>DefaultTaxCode</td><td>String</td><td>Get/Set the supplier's default tax code. It will be used if the Use account code checkbox is ticked in the front end.</td><td><ul><li>Cannot be NULL.
</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>  
<tr><td>DeliveryAddress1</td><td>String</td><td>Get/Set the supplier's first line of delivery address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DeliveryAddress2</td><td>String</td><td>Get/Set the supplier's second line of delivery address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DeliveryCity</td><td>String</td><td>Get/Set the supplier's delivery city name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>DeliveryContact</td><td>String</td><td>Get/Set the supplier's delivery contact name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>DeliveryCountry</td><td>String</td><td>Get/Set the supplier's delivery country name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DeliveryCounty_State</td><td>String</td><td>Get/Set the supplier's delivery county or state name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DeliveryFax</td><td>String</td><td>Get/Set the supplier's delivery fax number.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DeliveryName</td><td>String</td><td>Get/Set the supplier's delivery name.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DeliveryPhone</td><td>String</td><td>Get/Set the supplier's delivery phone nummber.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DeliveryPostCode</td><td>String</td><td>Get/Set the supplier's delivery post code.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>DeliveryRouteID</td><td>String</td><td>Get/Set the supplier's delivery route identifier.</td><td><ul><li>Cannot be longer than 50 characters long.</li><li>Must Be Upper case</li></ul></td></tr></td></tr>
<tr><td>DepartmentID</td><td>String</td><td>Get/Set the supplier's default department or tracking code identifier. This is used to tag transactions entered on the supplier. This can be overwritten in the transaction entry screens.</td><td><ul><li>Cannot be longer than 50 characters long.</li><li>Must Be Upper case</li></ul></td></tr></td></tr>
<tr><td>DiscountRate</td><td>Decimal</td><td>Get/Set the supplier's default discount rate.</td><td><ul><li>Cannot be negative.</li><li>Is expressed in percents and as such cannot be >= 1.</li></ul></td></tr></td></tr>
<tr><td>EDICentralID</td><td>String</td><td>Get/Set the supplier's central EDI identifier.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Email</td><td>String</td><td>Get/Set the supplier's email address.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Fax</td><td>String</td><td>Get/Set the supplier's fax number.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>GroupID</td><td>String</td><td>Get/Set the supplier's group identifier.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>HeadOfficeAccountID</td><td>String</td><td>Get/Set the supplier head office account ID. If this is set, the supplier must be a branch of the specified head office account.</td><td><ul><li>Cannot be NULL.</li><li>Cannot be empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr>
<tr><td>Hold</td><td>Int16</td><td>Get/Set the supplier on hold status:<li>0: not on hold</li><li>1: on hold for orders</li><li>2: on hold for orders and deliveries</li></td><td><ul></ul></td></tr></td></tr>
<tr><td>InternationalBankAccountNumber</td><td>String</td><td>Get/Set the supplier's bank IBAN.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
<tr><td>IsActive</td><td>Boolean</td><td>Get/Set the supplier's bank IBAN.</td><td><ul><li>Cannot be longer than 50 characters long.</li></ul></td></tr></td></tr> 
 
IsActive Boolean  Get/Set a flag indicating whether the supplier is active or not. 
  
IsFranchise Boolean  Get/Set a flag indicating if the supplier is a franchisee or not. This is only used for franchisee/ franchisor order to quote synchronisation. 
  
IsHeadOffice Boolean  Get/Set a flag indicating whether the supplier is a head office account. If set, the supplier will then elligible to be selected by a branch as its head office. 
  
LedgerType LedgerType  Get the LedgerType of the supplier. For a supplier this is always "purchases".  
MobilePhone String  Get/Set the supplier's mobile phone number. 
 Cannot be longer than 50 characters long.
 
Name String  Get/Set the supplier's name. Cannot be longer than 50 characters long.
 
Notes String  Get/Set notes associated with the supplier. 
 Cannot be longer than 4000 characters long.
 
PaymentMethodID String  Get/Set the supplier's payment method identifier.  Cannot be NULL.
Cannot be empty.
Cannot be longer than 50 characters long.
 
Phone String  Get/Set the supplier's phone nummber. Cannot be longer than 50 characters long.
 
PostCode String  Get/Set the supplier's post code. Cannot be longer than 50 characters long.
 
PriceCategoryID String  Get/Set the supplier's price category identifier. This will determine which set of prices apply to the supplier on a stock item. 
 Cannot be longer than 50 characters long.
Must be upper case.
 
PriceListID String  Get/Set the supplier's price list identifier. This applies special pricing per supplier based on quantity range and dates. 
 Cannot be longer than 50 characters long.
Must be upper case.
 
PriorityID String  Get/Set the supplier's priority identifier. 
 Cannot be longer than 50 characters long.
Must be upper case.
 
RegionID String  Get/Set the supplier's region identifier. 
 Cannot be longer than 50 characters long.
Must be upper case.
 
ShipViaID String  Get/Set the supplier's shipping via identifier.  Cannot be NULL.
Cannot be empty.
Cannot be longer than 50 characters long.
 
UseAccountTaxCode Boolean  Get/Set a flag indicating whether the supplier default tax code will be used over item tax codes when creating new invoices/orders/quotes from the front end.   
UseHeadOffice Boolean  Get/Set a flag indicating whether the supplier uses the head office capabilities or not. 
  
VATExemptReference String  Get/Set the supplier's tax exemption reference number. Cannot be longer than 50 characters long.
 
VATRegistrationNumber String  Get/Set the supplier's Tax registration number. Cannot be longer than 50 characters long.
 
WebAddress String  Get/Set the supplier's web site address. Cannot be longer than 50 characters long.
 

 