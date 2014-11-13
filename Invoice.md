Presentation of the Invoice data structure. Invoices can be created for customers and suppliers. 

## Invoice

`Invoice members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>AccountAddress1</td><td>String</td><td>Get/Set the customer/supplier account address's first line.</td><td><li>Cannot be more than 50 characters</td></tr>
<tr><td>AccountAddress2</td><td>String</td><td>Get/Set the customer/supplier account address 's second line.</td><td><li>Cannot be more than 50 characters</td></tr>
<tr><td>AccountBranchID</td><td>Int32</td><td>Get/Set the branch account ID for a head office invoice.</td><td></td></tr>
<tr><td>AccountID</td><td>Int32</td><td>Get/Set the unique identifier of the customer/supplier. 
</td><td><li>Cannot be neagtive or 0.</li></td></tr>
<tr><td>AccountName</td><td>String</td><td>Get/Set the customer/supplier account name. Is is duplicated here from the customer/supplier account record has it may have changed since the Invoice was created.</td><td><li>Cannot be null or empty.</li><li>Cannot be more than 50 characters.</li></td></tr> 
<tr><td>AccountTaxCode</td><td>String</td><td>Get/Set the account tax code if the customer/supplier uses a default tax code. This field is used only if the UseAccountTaxCode flag is set.</td><td><li>Cannot be more than 50 characters.</li></td></tr>  
<tr><td>AreaID</td><td>String</td><td>Get/Set the area unique identifier related to the Invoice.</td><td><li>Cannot be more than 50 characters.</li></td></tr> 
<tr><td>AuthorUserID</td><td>String</td><td>Get the unique identifier of the user who created the Invoice. 
</td><td><li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 8 characters long</li></td></tr> 
<tr><td>City</td><td>String</td><td>Get/Set customer/supplier city.</td><td><li>Cannot be more than 50 characters</li></td></tr>
<tr><td>Contact</td><td>String</td><td>Get/Set the customer/supplier contact name.</td><td><li>Cannot be more than 50 characters</li></td></tr>  
<tr><td>Country</td><td>String</td><td>Get/Set the customer/supplier country's name.</td><td><li>Cannot be more than 50 characters</li></td></tr>
<tr><td>County_State</td><td>String</td><td>Get/Set the customer/supplier county or state.</td><td><li>Cannot be more than 50 characters</li></td></tr>
<tr><td>CreationDate</td><td>DateTime</td><td>Get the Invoice creation date.</td><td></td></tr>
<tr><td>CurrencyCode</td><td>String</td><td>Get/Set the currency code of the Invoice.</td><td><li>Cannot be more than 50 characters</li><li>Cannot be null.</li><li>Cannot be Empty</li></td></tr>
<tr><td>DeliveryAddress1</td><td>String</td><td>Get/Set customer/supplier delivery address's fist line.</td><td><li>Cannot be more than 50 characters</li></td></tr> 
<tr><td>DeliveryAddress2</td><td>String</td><td>Get/Set customer/supplier delivery address's second line.</td><td><li>Cannot be more than 50 characters</li></td></tr> 
<tr><td>DeliveryAccountName</td><td>String</td><td>Get/Set customer/supplier delivery account name. The delivery account name can be different from the account name.</td><td><li>Cannot be more than 50 characters long</li></td></tr>
<tr><td>DeliveryCity</td><td>String</td><td>Get/Set the customer/supplier delivery city.</td><td><li>Cannot be more than 50 characters long</li></td></tr>
<tr><td>DeliveryCounty_State</td><td>String</td><td>Get/Set customer/supplier delivery county or state.</td><td><li>Cannot be more than 50 characters long</li></td></tr>
<tr><td>DeliveryCountry</td><td>String</td><td>Get/Set the customer/supplier delivery country.</td><td><li>Cannot be more than 50 characters long</li></td></tr>
<tr><td>DeliveryDate</td><td>DateTime</td><td>Get/Set the Invoice delivery date.</td><td>
<tr><td>DeliveryPostCode</td><td>String</td><td>Get/Set the customer/supplier delivery post code.</td><td><li>Cannot be more than 50 characters long</li></td></tr>
<tr><td>DepartmentID</td><td>String</td><td>Get/Set the default department ID</td><td><li>Cannot be null</li></td></tr> 
<tr><td>DiscountRate</td><td>Decimal</td><td>Get/Set the default discount rate for the Invoice.</td><td><li>Cannot be negative</li></td></tr> 
<tr><td>ExchangeRate</td><td>Decimal</td><td>Get/Set the currency exchange rate between the customer/supplier currency and the system base currency for the current Invoice.</td><td><li>Cannot be negative or 0</li></td></tr> 
<tr><td>ExcludeFromPrinting</td><td>Boolean</td><td>Get/Set a flag indicating whether the invoice should be included in the reports.</td><td></td></tr>
<tr><td>ExternalReference</td><td>String</td><td>Get/Set the Invoice external reference.</td><td>
<li>Cannot be null</li><li>Cannot be empty</li><li>Cannot be more than 50 characters long</li></td></tr> 
<tr><td>ForCollection</td><td>Boolean</td><td>Get/Set a flag indicating whether the Invoice is for collection or not.</td><td></td></tr>
  
 
 

  
Hold Int16  Get/Set the hold status of the invoice. 

Unknown List Class   
InvoiceDate DateTime  Get/Set the invoice date. 
  
InvoiceID Int32  Get the Invoice unique identifier. 
 Cannot be neagtive or 0.
 
InvoiceNumber String  Get/Set the Invoice number. Used only if the customer/supplier does not use auto-numbering for Invoices. 
 Cannot be null
Cannot be empty
Cannot be more than 50 characters long
 
IsPrinted Boolean  Get a flag indicating whether the invoice has been printed or not. 
  
Ledger LedgerType  Get the Invoice ledger type: Sales or Purchases. 
  
Lines InvoiceLine[]  Get the array of lines of the Invoice. There is not limit to the amount of lines an Invoice can have. 
  
Notes String  Get/Set some notes on the Invoice. 
 Cannot be more than 250 characters long
 
OrderDate DateTime  Get/Set the order date. 
  
OrderID Nullable<Int32>  Get the Order unique identifier if the Invoice has been created by promoting a Order. 
  
OrderNumber String  Get the Order number if the Invoice has been created by promoting a Order. 
 Cannot be more than 50 characters
 
PaymentMethodID String  Get/Set the customer/supplier payment method. 
 Cannot be more than 50 characters
 
Phone String  Get/Set the customer/supplier phone number. 
 Cannot be more than 50 characters long
 
PostCode String  Get/Set customer/supplier post code. 
 Cannot be more tan 50 characters long.
 
ShipmentViaID String  Get/Set the ship via unique identifier. 
 Cannot be more than 50 characters long.
 
Status String  Get the Invoice status: Processed or Posted. A posted invoice is not editable. 
  
UseAccountTaxCode Boolean  Get/Set a flag indiciating whether the customer/supplier chooses to use the tax code from itself rather than the ones coming from the stock items. This is only useful for interactive use, on the web service this does not do anything. 
 Cannot be null