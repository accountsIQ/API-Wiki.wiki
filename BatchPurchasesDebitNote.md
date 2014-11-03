Purchases batch debit note structure. Posts one debit note per debit note line. 

## BatchPurchasesDebitNote

`BatchPurchasesDebitNote members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>SupplierCode</td><td>String</td><td>Get the unique supplier code in the system.</td><td><ul><li>Cannot be more than 50 characters</li><li>Cannot be null or empty</li><li>Must be upper case.</li></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the debit note description.</td><td><ul><li>Cannot be null</li><li>Cannot be more than 500 characters long.</li></ul></td></tr>
<tr><td>ExchangeRate</td><td>[[Decimal]]</td><td>Get/Set the exchange rate between the supplier currency and the base currency. 
</td><td><ul><li>Cannot be 0 or negative.</li></ul></td></tr>
<tr><td>ExternalReference</td><td>String</td><td>Get/Set the debit note external reference.</td><td><ul><li>Cannot be more than 50 characters.</li><li>Cannot be NULL.</ul></td></tr>
<tr><td>DebitNoteDate</td><td>DateTime</td><td>Get/Set the debit note date.</td><td>
<tr><td>Lines</td><td>BatchSalesInvoiceLine</td><td>Get the array of lines making up the batch debit note. The lines have to be from the same supplier. There is no limit to the number of lines that can be added to a batch debit note.</td><td>
 


 
