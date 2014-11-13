Presentation of the CreditNote data structure. CreditNotes can be created for customers and suppliers. 

## CreditNote

`CreditNote members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>AccountAddress1</td><td>String</td><td>Get/Set the customer/supplier account address 's first line.</td><td><li>Cannot be more than 50 characters</td></tr>
<tr><td>AccountAddress2</td><td>String</td><td>Get/Set the customer/supplier account address 's second line.</td><td><li>Cannot be more than 50 characters</td></tr>
<tr><td>AccountBranchID</td><td>Int32</td><td>Get/Set the branch account ID for a head office `CreditNote`.</td><td></td></tr> 
<tr><td>AccountID</td><td>Int32</td><td>Get/Set the unique identifier of the customer/supplier.</td><td><ul><li>Cannot be neagtive or 0.</li></ul></td></tr></td>
<tr><td>AccountName</td><td>String</td><td>Get/Set the customer/supplier account name. It is duplicated here from the customer/supplier account record, as it may have changed since the CreditNote was created.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be more than 50 characters.</li></ul></td></tr></td>  
<tr><td>AccountTaxCode</td><td>String</td><td>Get/Set the account tax code if the customer/supplier uses a default tax code. This field is used only if the UseAccountTaxCode flag is set.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>  
<tr><td>AreaID</td><td>String</td><td>Get/Set the area unique identifier related to the CreditNote.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>AuthorUserID</td><td>String</td><td>Get the unique identifier of the user who created the CreditNote.</td><td><ul><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 8 characters long </li></ul></td></tr></td>
<tr><td>City</td><td>String</td><td>Get/Set customer/supplier city.</td><td><ul><li>Cannot be more than 50 characters</li></ul></td></tr></td>
<tr><td>Contact</td><td>String</td><td>Get/Set the customer/supplier contact name.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>Country</td><td>String</td><td>Get/Set the customer/supplier country's name.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>County_State</td><td>String</td><td>Get/Set the customer/supplier county or state.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td> 
<tr><td>CreationDate</td><td>DateTime</td><td>Get the CreditNote creation date.</td><td><ul></ul></td></tr></td> 
<tr><td>CurrencyCode</td><td>String</td><td>Get/Set the currency code of the CreditNote.</td><td><ul><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters long</li></ul></td></tr></td>  
<tr><td>DeliveryAddress1</td><td>String</td><td>Get/Set customer/supplier delivery address's fist line.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>DeliveryAddress2</td><td>String</td><td>Get/Set customer/supplier delivery address's second line.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>DeliveryAccountName</td><td>String</td><td>Get/Set customer/supplier delivery account name. The delivery account name can be different from the account name.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>DeliveryCity</td><td>String</td><td>Get/Set the customer/supplier delivery city.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>DeliveryCounty_State</td><td>String</td><td>Get/Set customer/supplier delivery county or state.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>DeliveryCountry</td><td>String</td><td>Get/Set the customer/supplier delivery country.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>DeliveryDate</td><td>DateTime</td><td>Get/Set the CreditNote delivery date.</td><td><ul></ul></td></tr></td>
<tr><td>DeliveryPostCode</td><td>String</td><td>Get/Set the customer/supplier delivery post code.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>DepartmentID</td><td>String</td><td>Get/Set the default department ID</td><td><ul><li>Cannot be null</li></ul></td></tr></td>
<tr><td>DiscountRate</td><td>Decimal</td><td>Get/Set the default discount rate for the CreditNote.</td><td><ul><li>Cannot be negative</li></ul></td></tr></td>  
<tr><td>ExchangeRate</td><td>Decimal</td><td>Get/Set the currency exchange rate between the customer/supplier currency and the system base currency for the current CreditNote.</td><td><ul><li>Cannot be negative or 0</li></ul></td></tr></td>  
<tr><td>ExcludeFromPrinting</td><td>Boolean</td><td>Get/Set a flag indicating whether the CreditNote should be included in the reports.</td><td><ul></ul></td></tr></td>
<tr><td>ExternalReference</td><td>String</td><td>Get/Set the CreditNote external reference.</td><td><ul><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>ForCollection</td><td>Boolean</td><td>Get/Set a flag indicating whether the CreditNote is for collection or not.</td><td><ul></ul></td></tr></td>
<tr><td>Hold</td><td>Int16</td><td>Get/Set the hold status of the CreditNote. Unknown List Class</td><td><ul></ul></td></tr></td>
<tr><td>CreditNoteDate</td><td>DateTime</td><td>Get/Set the CreditNote date.</td><td><ul></ul></td></tr></td>
<tr><td>CreditNoteID</td><td>Int32</td><td>Get the CreditNote unique identifier.</td><td><ul><li>Cannot be negative or 0</li></ul></td></tr></td>
<tr><td>CreditNoteNumber</td><td>String</td><td>Get/Set the CreditNote number. Used only if the customer/supplier does not use auto-numbering for CreditNotes.</td><td><ul><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters long</li></ul></td></tr></td>
<tr><td>IsPrinted</td><td>Boolean</td><td>Get a flag indicating whether the CreditNote has been printed or not.</td><td><ul></ul></td></tr></td>
<tr><td>Ledger</td><td>LedgerType</td><td>Get the CreditNote ledger type: Sales or Purchases.</td><td><ul></ul></td></tr></td>
<tr><td>Lines</td><td>InvoiceLine[]</td><td>Get the array of lines of the CreditNote. There is no limit to the amount of lines an CreditNote can have.</td><td><ul></ul></td></tr></td>
<tr><td>Notes</td><td>String</td><td>Get/Set some notes on the CreditNote.</td><td><ul><li>Cannot be more than 250 characters long</li></ul></td></tr></td>
<tr><td>OrderDate</td><td>DateTime</td><td>Get/Set the order date.</td><td><ul></ul></td></tr></td>
<tr><td>OrderID</td><td>Nullable <br> < Int32 > </td><td>Get the Order unique identifier if the CreditNote has been created by promoting a Order.</td><td><ul></ul></td></tr></td>
<tr><td>OrderNumber</td><td>String</td><td>Get the Order unique identifier if the CreditNote has been created by promoting a Order.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td> 
<tr><td>PaymentMethodID</td><td>String</td><td>Get/Set the customer/supplier payment method.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td> 
<tr><td>Phone</td><td>String</td><td>Get/Set the customer/supplier phone number.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td> 
<tr><td>PostCode</td><td>String</td><td>Get/Set customer/supplier post code.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td>     
<tr><td>ShipmentViaID</td><td>String</td><td>Get/Set the ship via unique identifier.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr></td> 
<tr><td>Status</td><td>String</td><td>Get the CreditNote status: Processed or Posted. A posted CreditNote is not editable.</td><td><ul></ul></td></tr></td>  
<tr><td>UseAccountTaxCode</td><td>Boolean</td><td>Get/Set a flag indicating whether the customer/supplier chooses to use the tax code from itself rather than the ones coming from the stock items. This is only useful for interactive use, on the web service this does not do anything.</td><td><ul><li>Cannot be null</li></ul></td></tr></td>
</table>