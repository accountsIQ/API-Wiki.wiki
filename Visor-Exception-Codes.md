These codes represent the different possible errors reported by the web service during execution of the requests.

##Error Codes

`VisorExceptionCodes`

<table>
<tr><th>Code</th><th>Value</th><th>Description</th></tr>
<tr><td>SUCCESS</td><td>0x0000</td><td>Success</td></tr>
<tr><td>UNKNOWN</td><td>0x0001</td><td>An unknown error happened.</td></tr>
<tr><td>READ_ONLY</td><td>0x0002</td><td>Read-only property.</td></tr>
<tr><td>ITEMGROUP_ID_IS_NULL</td><td>0x0100</td><td>The item group identifier cannot be NULL.</td></tr>
<tr><td>ITEMGROUP_ID_IS_EMPTY</td><td>0x0101</td><td>The item group identifier cannot be empty.</td></tr>
<tr><td>ITEMGROUP_ID_IS_TOO_LONG</td><td>0x0102</td><td>The item group identifier cannot be more than 50 characters long.</td></tr>
<tr><td>ITEMGROUP_ID_IS_NOT_UPPERCASE</td><td>0x0103</td><td>The item group identifier must be upper case.</td></tr>
<tr><td>ITEMGROUP_DESCRIPTION_IS_NULL</td><td>0x0104</td><td>The item group description cannot be NULL.</td></tr>
<tr><td>ITEMGROUP_DESCRIPTION_IS_TOO_LONG</td><td>0x0105</td><td>The item group description cannot be more than 50 characters long.</td></tr>
<tr><td>ITEMGROUP_ID_DOES_NOT_EXIST</td><td>0x0106</td><td>The specified item group identifier does not exist. Please create it first before attempting to use it.</td></tr>
<tr><td>ITEMSUBGROUP_ID_IS_NULL</td><td>0x0200</td><td>The item sub-group identifier cannot be NULL.</td></tr>
<tr><td>ITEMSUBGROUP_ID_IS_EMPTY</td><td>0x0201</td><td>The item sub-group identifier cannot be empty.</td></tr>
<tr><td>ITEMSUBGROUP_ID_IS_TOO_LONG</td><td>0x0202</td><td>The item sub-group identifier cannot be more than 50 characters long.</td></tr>
<tr><td>ITEMSUBGROUP_ID_IS_NOT_UPPERCASE</td><td>0x0203</td><td>The item sub-group identifier must be upper case.</td></tr>
<tr><td>ITEMSUBGROUP_DESCRIPTION_IS_NULL</td><td>0x0204</td><td>The item sub-group description cannot be NULL.</td></tr>
<tr><td>ITEMSUBGROUP_DESCRIPTION_IS_TOO_LONG</td><td>0x0205</td><td>The item sub-group description cannot be more than 50 characters long.</td></tr>
<tr><td>ITEMSUBGROUP_ID_DOES_NOT_EXIST</td><td>0x0206</td><td>The specified item sub-group identifier does not exist. Please create it first before attempting to use it.</td></tr>
<tr><td>LOCATION_ID_IS_NULL</td><td>0x0300</td><td>The location identifier cannot be NULL.</td></tr>
<tr><td>LOCATION_ID_IS_EMPTY</td><td>0x0301</td><td>The location identifier cannot be empty.</td> </tr>
<tr><td>LOCATION_ID_IS_TOO_LONG</td><td>0x0302</td><td>The location identifier cannot be more than 50 characters long.</td> </tr>
<tr><td>LOCATION_ID_IS_NOT_UPPERCASE</td><td>0x0303</td><td>The location identifier must be upper case.</td> </tr>
<tr><td>LOCATION_DESCRIPTION_IS_NULL</td><td>0x0304</td><td>The location description cannot be NULL.</td> </tr>
<tr><td>LOCATION_DESCRIPTION_IS_TOO_LONG</td><td>0x0305</td><td>The location description cannot be more than 50 characters long.</td> </tr>
<tr><td>LOCATION_ID_DOES_NOT_EXIST</td><td>0x0306</td><td>The specified location identifier does not exist. Please create it first before attempting to use it.</td> </tr>
<tr><td>SUBLOCATION_ID_IS_NULL</td><td>0x0400</td><td>The sub-location identifier cannot be NULL.</td> </tr>
<tr><td>SUBLOCATION_ID_IS_EMPTY</td><td>0x0401</td><td>The sub-location identifier cannot be empty.</td> </tr>
<tr><td>SUBLOCATION_ID_IS_TOO_LONG</td><td>0x0402</td><td>The sub-location identifier cannot be more than 50 characters long.</td> </tr>
<tr><td>SUBLOCATION_ID_IS_NOT_UPPERCASE</td><td>0x0403</td><td>The sub-location identifier must be upper case.</td> </tr>
<tr><td>SUBLOCATION_ID_DOES_NOT_EXIST</td><td>0x0405</td><td>The specified sub-location identifier does not exist. Please create it first before attempting to use it.</td> </tr>
<tr><td>ITEMTYPE_ID_IS_NULL</td><td>0x0500</td><td>The item type identifier cannot be NULL.</td></tr>
<tr><td>ITEMTYPE_ID_IS_EMPTY</td><td>0x0501</td><td>The item type identifier cannot be empty.</td> </tr>
<tr><td>ITEMTYPE_ID_IS_TOO_LONG</td><td>0x0502</td><td>The item type identifier cannot be more than 50 characters long.</td></tr>
<tr><td>ITEMTYPE_ID_IS_NOT_UPPERCASE</td><td>0x0503</td><td>The item type identifier must be upper case.</td></tr>
<tr><td>ITEMTYPE_DESCRIPTION_IS_NULL</td><td>0x0504</td><td>The item type description cannot be NULL.</td></tr>
<tr><td>ITEMTYPE_DESCRIPTION_IS_TOO_LONG</td><td>0x0505</td><td>The item type description cannot be more than 50 characters long.</td></tr>
<tr><td>ITEMTYPE_ID_DOES_NOT_EXIST</td><td>0x0506</td><td>The specified item type identifier does not exist. Please create it first before attempting to use it.</td></tr>
<tr><td>STOCKITEM_ID_IS_NULL</td><td> 0x0600</td><td> The stock item identifier cannot be NULL.</td>  </tr>
<tr><td>STOCKITEM_ID_IS_EMPTY</td><td> 0x0601</td><td> The stock item identifier cannot be empty.</td>  </tr>
<tr><td>STOCKITEM_ID_IS_TOO_LONG</td><td> 0x0602</td><td> The stock item identifier cannot be more than 50 characters long.</td>  </tr>
<tr><td>STOCKITEM_ID_IS_NOT_UPPERCASE</td><td>0x0603</td><td> The stock item identifier must be upper case.</td>  </tr>
<tr><td>STOCKITEM_DESCRIPTION_IS_NULL</td><td>0x0604</td><td> The stock item description cannot be NULL.</td>  </tr>
<tr><td>STOCKITEM_DESCRIPTION_IS_TOO_LONG</td><td>0x0605</td><td> The stock item description cannot be more than 50 characters long.</td> </tr> 
<tr><td>STOCKITEM_MARGIN_IS_NEGATIVE</td><td>0x0606</td><td> The stock item margin cannot be less than 0%.</td> </tr>
<tr><td>STOCKITEM_URN_IS_NULL</td><td>0x0607</td><td> The stock item Universal Resource Number cannot be NULL.</td>  </tr>
<tr><td>STOCKITEM_URN_IS_EMPTY</td><td>0x0608</td><td> The stock item Universal Resource Number cannot be empty.</td>  </tr>
<tr><td>STOCKITEM_URN_IS_TOO_LONG</td><td>0x0609</td><td> The stock item Universal Resource Number cannot be more than 50 characters long. 
<tr><td>STOCKITEM_PRICE_IS_NEGATIVE</td><td>0x060A</td><td> The stock item price cannot be negative.</td> </tr> 
<tr><td>STOCKITEM_ID_DOES_NOT_EXIST</td><td>0x060B</td><td> The specified stock item identifier does not exist. Please create it before attempting to use it.</td></tr>
<tr><td>LOCATION_ID_IS_NULL</td><td>0x0300</td><td>The location identifier cannot be NULL.</td></tr>
<tr><td>LOCATION_ID_IS_EMPTY</td><td>0x0301</td><td>The location identifier cannot be empty.</td> </tr>
<tr><td>LOCATION_ID_IS_TOO_LONG</td><td>0x0302</td><td>The location identifier cannot be more than 50 characters long.</td> </tr>
<tr><td>LOCATION_ID_IS_NOT_UPPERCASE</td><td>0x0303</td><td>The location identifier must be upper case.</td></tr> 
<tr><td>LOCATION_DESCRIPTION_IS_NULL</td><td>0x0304</td><td>The location description cannot be NULL.</td> </tr>
<tr><td>LOCATION_DESCRIPTION_IS_TOO_LONG</td><td>0x0305</td><td>The location description cannot be more than 50 characters long.</td> </tr>
<tr><td>LOCATION_ID_DOES_NOT_EXIST</td><td>0x0306</td><td>The specified location identifier does not exist. Please create it first before attempting to use it.</td> </tr>
<tr><td>SUBLOCATION_ID_IS_NULL</td><td>0x0400</td><td>The sub-location identifier cannot be NULL.</td> </tr>
<tr><td>SUBLOCATION_ID_IS_EMPTY</td><td>0x0401</td><td>The sub-location identifier cannot be empty.</td> </tr>
<tr><td>SUBLOCATION_ID_IS_TOO_LONG</td><td>0x0402</td><td>The sub-location identifier cannot be more than 50 characters long.</td> </tr>
<tr><td>SUBLOCATION_ID_IS_NOT_UPPERCASE</td><td>0x0403</td><td>The sub-location identifier must be upper case.</td> </tr>
<tr><td>SUBLOCATION_ID_DOES_NOT_EXIST</td><td>0x0405</td><td>The specified sub-location identifier does not exist. Please create it first before attempting to use it.</td> </tr>
<tr><td>ITEMTYPE_ID_IS_NULL</td><td>0x0500</td><td>The item type identifier cannot be NULL.</td></tr>
<tr><td>ITEMTYPE_ID_IS_EMPTY</td><td>0x0501</td><td>The item type identifier cannot be empty.</td> </tr>
<tr><td>ITEMTYPE_ID_IS_TOO_LONG</td><td>0x0502</td><td>The item type identifier cannot be more than 50 characters long.</td></tr>
<tr><td>ITEMTYPE_ID_IS_NOT_UPPERCASE</td><td>0x0503</td><td>The item type identifier must be upper case.</td></tr>
<tr><td>ITEMTYPE_DESCRIPTION_IS_NULL</td><td>0x0504</td><td>The item type description cannot be NULL.</td></tr>
<tr><td>ITEMTYPE_DESCRIPTION_IS_TOO_LONG</td><td>0x0505</td><td>The item type description cannot be more than 50 characters long.</td></tr>
<tr><td>ITEMTYPE_ID_DOES_NOT_EXIST</td><td>0x0506</td><td>The specified item type identifier does not exist. Please create it first before attempting to use it.</td> </tr>
<tr><td>STOCKITEM_ID_IS_NULL</td><td> 0x0600</td><td> The stock item identifier cannot be NULL.</td>  </tr>
<tr><td>STOCKITEM_ID_IS_EMPTY</td><td> 0x0601</td><td> The stock item identifier cannot be empty.</td>  </tr>
<tr><td>STOCKITEM_ID_IS_TOO_LONG</td><td> 0x0602</td><td> The stock item identifier cannot be more than 50 characters long.</td>  </tr>
<tr><td>STOCKITEM_ID_IS_NOT_UPPERCASE</td><td>0x0603</td><td> The stock item identifier must be upper case.</td>  </tr>
<tr><td>STOCKITEM_DESCRIPTION_IS_NULL</td><td>0x0604</td><td> The stock item description cannot be NULL.</td>  </tr>
<tr><td>STOCKITEM_DESCRIPTION_IS_TOO_LONG</td><td>0x0605</td><td> The stock item description cannot be more than 50 characters long.</td>  </tr>
<tr><td>STOCKITEM_MARGIN_IS_NEGATIVE</td><td>0x0606</td><td> The stock item margin cannot be less than 0%.</td> </tr>
<tr><td>STOCKITEM_URN_IS_NULL</td><td>0x0607</td><td> The stock item Universal Resource Number cannot be NULL.</td>  </tr>
<tr><td>STOCKITEM_URN_IS_EMPTY</td><td>0x0608</td><td> The stock item Universal Resource Number cannot be empty.</td>  </tr>
<tr><td>STOCKITEM_URN_IS_TOO_LONG</td><td>0x0609</td><td> The stock item Universal Resource Number cannot be more than 50 characters long. 
<tr><td>STOCKITEM_PRICE_IS_NEGATIVE</td><td>0x060A</td><td> The stock item price cannot be negative.</td>  </tr>
<tr><td>STOCKITEM_ID_DOES_NOT_EXIST</td><td>0x060B</td><td> The specified stock item identifier does not exist. Please create it before attempting to use it.</td></tr>
<tr><td>GLACCOUNT_CODE_IS_NULL</td><td>0x0800</td><td>The GL Account code cannot be NULL.</td></tr>
<tr><td>GLACCOUNT_CODE_IS_EMPTY</td><td>0x0801</td><td>The GL Account code cannot be empty.</td></tr>
<tr><td>GLACCOUNT_CODE_IS_TOO_LONG</td><td>0x0802</td><td>The GL Account code cannot be more than 50 characters long.</td></tr>
<tr><td>GLACCOUNT_CODE_IS_NOT_UPPERCASE</td><td>0x0803</td><td>The GL Account code must be upper case.</td></tr>
<tr><td>GLACCOUNT_NAME_IS_NULL</td><td>0x0804</td><td>The GL Account name cannot be NULL.</td></tr>
<tr><td>GLACCOUNT_NAME_IS_TOO_LONG</td><td>0x0805</td><td>The GL Account name are more than 50 characters long.</td></tr>
<tr><td>GLACCOUNT_NOTES_IS_TOO_LONG</td><td>0x0806</td><td>The GL Account notes are more than 250 characters long.</td></tr>
<tr><td>GLACCOUNT_STOCK_CODE_DOES_NOT_EXIST</td><td>0x0807</td><td>The specified stock GL account code does not exist or is not a Posting account. Please create it first before attempting to use it.</td></tr>
<tr><td>GLACCOUNT_JOURNAL_CODE_DOES_NOT_EXIST</td><td>0x0808</td><td>The specified journal GL account code does not exist or is not a Posting account. Please create it first before attempting to use it.</td></tr>
<tr><td>GLACCOUNT_TYPE_CANNOT_BE_TYPE_CONTROL</td><td>0x080D</td><td>The specified GL account is not a posting account.</td></tr>


<tr><td>GLGROUP_ID_IS_NULL</td><td>0x0900</td><td>The GL group ID cannot be NULL.</td></tr>
<tr><td>GLGROUP_ID_IS_EMPTY</td><td>0x0901</td><td>The GL group ID cannot be empty.</td> </tr>
<tr><td>GLGROUP_ID_IS_TOO_LONG</td><td>0x0902</td><td>The GL group ID cannot be more than 50 characters long.</td> </tr>
<tr><td>GLGROUP_ID_IS_NOT_UPPERCASE</td><td>0x0903</td><td>The GL group ID must be upper case.</td> </tr>
<tr><td>CURRENCY_CODE_IS_NULL</td><td>0x0A00</td><td>The currency code cannot be NULL.</td></tr>
<tr><td>CURRENCY_CODE_IS_EMPTY</td><td>0x0A01</td><td>The currency code cannot be empty.</td></tr>
<tr><td>CURRENCY_CODE_IS_TOO_LONG</td><td>0x0A02</td><td>The currency code cannot be more than 50 characters long.</td></tr>
<tr><td>CURRENCY_CODE_IS_NOT_UPPERCASE</td><td>0x0A03</td><td>The currency code must be upper case.</td></tr>
<tr><td>CURRENCY_CODE_DOES_NOT_EXIST</td><td>0x0A04</td><td>The specified currency code does not exist. Please create it before attempting to use it.</td></tr>
<tr><td>GLCATEGORY_ID_IS_NULL</td><td>0x0B00</td><td>The GL category identifier cannot be NULL.</td></tr>
<tr><td>GLCATEGORY_ID_IS_EMPTY</td><td>0x0B01</td><td>The GL category identifier cannot be empty.</td></tr>
<tr><td>GLCATEGORY_ID_IS_TOO_LONG</td><td>0x0B02</td><td>The GL category identifier cannot be more than 50 characters long.</td></tr>
<tr><td>GLCATEGORY_ID_IS_NOT_UPPERCASE</td><td>0x0B03</td><td>The GL category identifier must be upper case.</td></tr>
<tr><td>GLCATEGORY_DESCRIPTION_IS_NULL</td><td>0x0B04</td><td>The GL category description cannot be NULL.</td></tr>
<tr><td>GLCATEGORY_DESCRIPTION_IS_TOO_LONG</td><td>0x0B05</td><td>The GL category description be more than 50 characters long.</td></tr>
<tr><td>GLSUBCATEGORY_ID_IS_NULL</td><td>0x0C00</td><td>The GL sub-category identifier cannot be NULL.</td></tr>
<tr><td>GLSUBCATEGORY_ID_IS_EMPTY</td><td>0x0C01</td><td>The GL sub-category identifier cannot be empty.</td></tr>
<tr><td>GLSUBCATEGORY_ID_IS_TOO_LONG</td><td>0x0C02</td><td>The GL sub-category identifier cannot be more than 50 characters long.</td></tr>
<tr><td>GLSUBCATEGORY_ID_IS_NOT_UPPERCASE</td><td>0x0C03</td><td>The GL sub-category identifier must be upper case.</td></tr>
<tr><td>GLSUBCATEGORY_DESCRIPTION_IS_NULL</td><td>0x0C04</td><td>The GL sub-category description cannot be NULL.</td></tr>
<tr><td>GLSUBCATEGORY_DESCRIPTION_IS_TOO_LONG</td><td>0x0C05</td><td>The GL sub-category description be more than 50 characters long.</td></tr>
<tr><td>DEPARTMENT_ID_IS_NULL</td><td>0x0D00</td><td>The department identifier cannot be NULL.</td>  </tr>
<tr><td>DEPARTMENT_ID_IS_EMPTY</td><td>0x0D01</td><td>The department identifier cannot be empty.</td>  </tr>
<tr><td>DEPARTMENT_ID_IS_TOO_LONG</td><td>0x0D02</td><td>The department identifier cannot be more than 500 characters long.</td>  </tr>
<tr><td>DEPARTMENT_ID_IS_NOT_UPPERCASE</td><td>0x0D03</td><td>The department identifier must be upper case.</td></tr>
<tr><td>DEPARTMENT_DESCRIPTION_IS_NULL</td><td>0x0D04</td><td>The department description cannot be NULL.</td></tr>
<tr><td>DEPARTMENT_ID_DOES_NOT_EXIST</td><td>0x0D05</td><td>The specified department identifier does not exist. Please create it first before attempting to use it.</td></tr>
<tr><td>ORDERED_QUANTITY_IS_NEGATIVE</td><td>0x0E00</td><td>Error while setting the quantity: it cannot be negative.</td></tr>
<tr><td>ORDERED_QUANTITY_IS_LESS_THAN_DELIVERED_QUANTITY</td><td>0x0E01</td><td>The ordered quantity cannot be reduced to less than the delivered quantity.</td></tr>
<tr><td>NOTES_IS_TOO_LONG<td>0x0E03</td><td>The notes information is too long. Cannot be more than 250 characters.</td></tr>
<tr><td>GROSS_AMOUNT_IS_NEGATIVE<td>0x0E04</td><td>The Gross amount cannot be negative.</td></tr>
<tr><td>GROSS_AMOUNT_CANNOT_RECALCULATE_ORDERED_QUANTITY_IS_ZERO<td>0x0E05</td><td>The Gross amount cannot be recalculated as the ordered quantity is 0.</td></tr>
<tr><td>ORDER_ID_DOES_NOT_EXIST<td>0x0F00</td><td>The specified Order ID does not exist. Please create it before attempting to use it.</td></tr>
<tr><td>ORDER_NUMBER_IS_NULL<td>0x0F01</td><td>The order number cannot be NULL.</td></tr>
<tr><td>ORDER_NUMBER_IS_EMPTY<td>0x0F02</td><td>The order number cannot be EMPTY.</td></tr>
<tr><td>ORDER_NUMBER_IS_TOO_LONG<td>0x0F03</td><td>The order number cannot be more than 50 characters long.</td></tr>
<tr><td>ORDER_EXTERNAL_REFERENCE_IS_NULL<td>0x0F04</td><td>The order external reference cannot be NULL.</td></tr>
<tr><td>ORDER_EXTERNAL_REFERENCE_IS_EMPTY<td>0x0F05</td><td>The order external reference cannot be EMPTY.</td></tr>
<tr><td>ORDER_EXTERNAL_REFERENCE_IS_TOO_LONG<td>0x0F06</td><td>The order external reference cannot be more than 50 characters long.</td></tr>
<tr><td>ORDER_NUMBER_CANNOT_BE_CHANGED_ONCE_PROCESSED<td>0x0F07</td><td>The order number cannot be changed after creation.</td></tr>
<tr><td>ORDER_LINE_ID_DOES_NOT_EXIST<td>0x0F08</td><td>The specified order line does not exist. Please create it before attempting to use it.</td></tr>
<tr><td>ORDER_NOTES_IS_TOO_LONG<td>0x0F09</td><td>The order external reference cannot be more than 50 characters long.</td></tr>
<tr><td>QUOTELINE_ID_DOES_NOT_EXIST<td>0x1000</td><td>The specified quote line identifier does not exist. Please create it before attempting to use it.</td></tr>
<tr><td>AREA_ID_IS_NULL<td>0x1100</td><td>The area identifier cannot be NULL.</td></tr>
<tr><td>AREA_ID_IS_EMPTY<td>0x1101</td><td>The area identifier cannot be empty.</td></tr>
<tr><td>AREA_ID_IS_TOO_LONG<td>0x1102</td><td>The area identifier cannot be more than 10 characters long.</td></tr>
<tr><td>AREA_ID_IS_NOT_UPPERCASE<td>0x1103</td><td>The area identifier must be upper case.</td></tr>
<tr><td>AREA_ID_DOES_NOT_EXIST<td>0x1104</td><td>The specified area identifier does not exist. Please create it before attempting to use it.</td></tr>
<tr><td>PAYMENT_METHOD_ID_IS_NULL<td>0x1200</td><td>The payment method identifier cannot be NULL.</td></tr>
<tr><td>PAYMENT_METHOD_ID_IS_EMPTY<td>0x1201</td><td>The payment method identifier cannot be empty.</td></tr>
<tr><td>PAYMENT_METHOD_ID_IS_EMPTY<td>0x1201</td><td>The payment method identifier cannot be empty.</td></tr>
PAYMENT_METHOD_ID_IS_TOO_LONG 0x1202 The payment method identifier cannot be more than 50 characters long. 
PAYMENT_METHOD_ID_IS_NOT_UPPERCASE 0x1203 The payment method identifier must be upper case. 
PAYMENT_METHOD_ID_DOES_NOT_EXIST 0x1204 The specified payment method identifier does not exist. Please create it before attempting to use it. 
SHIP_VIA_ID_IS_NULL 0x1300 The ship via identifier cannot be NULL. 
SHIP_VIA_ID_IS_EMPTY 0x1301 The ship via identifier cannot be empty. 
SHIP_VIA_ID_IS_TOO_LONG 0x1302 The ship via identifier cannot be more than 50 characters long. 
SHIP_VIA_ID_IS_NOT_UPPERCASE 0x1303 The ship via identifier must be upper case. 
ACCOUNT_NAME_IS_NULL 0x1400 The account name cannot be NULL. 
ACCOUNT_NAME_IS_EMPTY 0x1401 The account name cannot be empty. 
ACCOUNT_NAME_IS_TOO_LONG 0x1402 The account name cannot be more than 50 characters long. 
ACCOUNT_ADDRESS_IS_TOO_LONG 0x1403 The account address cannot be more than 50 characters long. 
ACCOUNT_PHONE_IS_TOO_LONG 0x1404 The account phone number cannot be more than 50 characters long. 
ACCOUNT_ID_IS_NEGATIVE_OR_ZERO 0x1405 The account identifier cannot be negative or 0. 
ACCOUNT_ID_DOES_NOT_EXIST 0x1406 The account identifier does not exist. Please create it before attempting to use it. 
DELIVERY_REFERENCE_IS_NULL 0x1500 The delivery reference cannot be NULL. 
DELIVERY_REFERENCE_IS_EMPTY 0x1501 The delivery reference cannot be empty. 
DELIVERY_REFERENCE_IS_TOO_LONG 0x1502 The delivery reference cannot be more than 50 characters long. 
DELIVERY_QUANTITY_IS_NEGATIVE_OR_ZERO 0x1503 The delivery quantity cannot be negative or 0. 
DELIVERY_QUANTITY_CANNOT_BE_GREATER_THAN_OUTSTANDING_QUANTITY 0x1504 The delivery quantity cannot be greater than the order line outstanding quantity. 
INVOICED_QUANTITY_IS_NEGATIVE 0x1600 Error while setting the quantity: it cannot be negative. 
INVOICED_QUANTITY_IS_LESS_THAN_DELIVERED_QUANTITY 0x1601 The invoiced quantity cannot be reduced to less than the delivered quantity. 
GROSS_AMOUNT_CANNOT_RECALCULATE_INVOICED_QUANTITY_IS_ZERO 0x1602 Cannot recalculate the gross amount, the invoice quantity is zero. 
INVOICE_NUMBER_IS_NULL 0x1700 The invoice number cannot be NULL. 
INVOICE_NUMBER_IS_EMPTY 0x1701 The invoice number cannot be empty. 
INVOICE_NUMBER_IS_TOO_LONG 0x1702 The invoice number cannot be more than 50 characters. 
INVOICE_EXTERNAL_REFERENCE_IS_NULL 0x1703 The invoice external reference cannot be NULL. 
INVOICE_EXTERNAL_REFERENCE_IS_EMPTY 0x1704 The invoice external reference cannot be empty. 
INVOICE_EXTERNAL_REFERENCE_IS_TOO_LONG 0x1705 The invoice external reference cannot be more than 50 characters. 
INVOICE_NOTES_IS_TOO_LONG 0x1706 The invoice notes cannot be more than 250 characters. 
INVOICE_ID_DOES_NOT_EXIST 0x1707 The specified invoice identifier does not exist. Please create it before attempting to use it. 
INVOICE_NUMBER_CANNOT_BE_CHANGED_ONCE_PROCESSED 0x1708 The invoice number can only be specified at creation time. 
TRANSACTION_ALLOCATION_REFERENCE_IS_NULL 0x1800 The allocation reference cannot be NULL. 
TRANSACTION_ALLOCATION_AMOUNT_CANNOT_BE_NEGATIVE_OR_ZERO 0x1801 The allocation amount cannot be negative or 0. 
TRANSACTION_IS_NOT_ALLOCATABLE 0x1802 Only sales/purchases invoice/note, journals or payment/receipt can be allocated. One/both transactions does not support allocation. 
TRANSACTION_CANNOT_ALLOCATE_FULLY_ALLOCATED_TRANSACTION 0x1803 Cannot allocate fully allocated transaction(s.) 
TRANSACTION_CANNOT_ALLOCATE_MORE_THAN_OUTSTANSING_AMOUNT 0x1804 Cannot allocate more than is outstanding. 
TRANSACTION_CANNOT_BE_ALLOCATED_INCOMPATIBLE_TYPES 0x1805 Cannot allocate the two types of transaction together. 
TRANSACTION_CANNOT_ALLOCATE_CROSS_ACCOUNT 0x1806 Cannot allocate two transactions from two different accounts. 
SALES_BATCH_INVOICE_ERROR_WHILE_CREATING_TRANSACTION_LINES 0x2000 Error while creating the transaction journal line entries. 
INVALID_STATE_ENTITY_OR_STOCKITEM_IS_NULL 0x10000 Error: the given entity or stock item is null. 
INVALID_STATE_FAILED_TO_CREATE_STOCKITEM 0x10001 Error: an unknown error happened while trying to save a stock item. 
INVALID_STATE_ENTITY_OR_LOCATION_IS_NULL 0x10002 Error: the given entity or location is null. 
INVALID_STATE_FAILED_TO_CREATE_LOCATION 0x10003 Error: an unknown error happened while trying to save a location. 
INVALID_STATE_ENTITY_OR_SUBLOCATION_IS_NULL 0x10004 Error: the given entity or sub-location is null. 
INVALID_STATE_FAILED_TO_CREATE_SUBLOCATION 0x10005 Error: an unknown error happened while trying to save a sub-location. 
INVALID_STATE_ENTITY_OR_ITEMTYPE_IS_NULL 0x10006 Error: the given entity or item type is null. 
INVALID_STATE_FAILED_TO_CREATE_ITEMTYPE 0x10007 Error: an unknown error happened while trying to save an item type. 
INVALID_STATE_ENTITY_OR_ITEMGROUP_IS_NULL 0x10008 Error: the given entity or item group is null. 
INVALID_STATE_FAILED_TO_CREATE_ITEMGROUP 0x10009 Error: an unknown error happened while trying to save an item group. 
INVALID_STATE_ENTITY_OR_ITEMSUBGROUP_IS_NULL 0x1000A Error: the given entity or item sub-group is null. 
INVALID_STATE_FAILED_TO_CREATE_ITEMSUBGROUP 0x1000B Error: an unknown error happened while trying to save an item sub-group. 
INVALID_STATE_ENTITY_OR_ORDERLINE_IS_NULL 0x1000C Error: the given entity or order line is null. 
INVALID_STATE_FAILED_TO_CREATE_ORDERLINE 0x1000D Error: an unknown error happened while trying to save a sales order line. 
INVALID_STATE_ENTITY_OR_ORDER_IS_NULL 0x1000E Error: the given entity or order is null. 
INVALID_STATE_FAILED_TO_CREATE_ORDER 0x1000F Error: an unknown error happened while trying to save an order. 
INVALID_STATE_FAILED_TO_DELETE_ORDERLINE 0x10010 Error: an unknown error happened while trying to delete an order line. 
INVALID_STATE_FAILED_TO_UPDATE_ORDERLINE 0x10011 Error: an unknown error happened while trying to update an order line. 
INVALID_STATE_FAILED_TO_LOAD_ORDERLINE 0x10012 Error: an unknown error happened while trying to load an order line. 
INVALID_STATE_ENTITY_OR_DELIVERY_LINE_IS_NULL 0x10013 Error: the given entity or delivery line is null. 
INVALID_STATE_FAILED_TO_DELIVER_LINE 0x10014 Error: an unknown error happened while trying to deliver an order line. 
INVALID_STATE_ENTITY_OR_INVOICELINE_IS_NULL 0x10015 Error: the given entity or invoice line is null. 
INVALID_STATE_FAILED_TO_LOAD_INVOICELINE 0x10016 Error: an unknown error happened while trying to load invoice line. 
INVALID_STATE_FAILED_TO_DELETE_INVOICELINE 0x10017 Error: an unknown error happened while trying to delete an invoice line. 
INVALID_STATE_FAILED_TO_UPDATE_INVOICELINE 0x10018 Error: an unknown error happened while trying to update an invoice line. 
INVALID_STATE_FAILED_TO_CREATE_INVOICE 0x10019 Error: an unknown error happened while trying to create an invoice. 
INVALID_STATE_ENTITY_OR_INVOICE_IS_NULL 0x1001A Error: the specified entity or invoice is null. 
INVALID_STATE_FAILED_TO_POST_INVOICE 0x1001B Error: an unknown error happened while trying to post an invoice. 
INVALID_STATE_ENTITY_OR_TRANSACTION_IS_NULL 0x1001C Error: either the specified entity or transaction is null. 
INVALID_STATE_FAILED_TO_PERFORM_ALLOCATION 0x1001D Error: an unknown error happened while trying to perform an allocation. 
DISCOUNT_RATE_IS_NEGATIVE 0x20000 The discount rate cannot be negative. 
DISCOUNT_RATE_IS_100_PERCENT_OR_MORE 0x20001 The discount rate cannot be greater than or equal to 100% (i.e. cannot be >= 1). 
EXCHANGE_RATE_IS_NEGATIVE_OR_ZERO 0x20002 The exchange rate cannot be negative or zero. 
WS_INVALIDTOKEN 0x30000 Error: invalid or expired token. 
</table>
