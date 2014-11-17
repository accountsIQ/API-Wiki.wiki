Sales batch credit note structure. Posts one credit note per credit note line. 

## BatchSalesCreditNote

`BatchSalesCreditNote members`


<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>CustomerCode</td><td>String</td><td>Get the unique customer code in the system.</td><td><ul><li>Cannot be more than 50 characters</li><li>Cannot be null or empty</li><li>Must be upper case</li></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the credit note description.</td><td><ul><li>Cannot be more than 500 characters long.</li><li>Cannot be Null.</ul></td></tr>
<tr><td>ExchangeRate</td><td>Decimal</td><td>Get/Set the exchange rate between the customer currency and the base currency.</td><td><ul><li>Cannot be 0 or negative.</li></ul></td></tr>
<tr><td>ExternalReference</td><td>String</td><td>Get/Set the credit note external reference.</td><td><ul><li>Cannot be null.</li><li>Cannot be longer than 50 characters long.</ul></td></tr>
<tr><td>CreditNoteDate</td><td>DateTime</td><td>Get/Set the credit note date.</td><td><ul></ul></td></tr>
<tr><td>Lines</td><td>[[BatchSalesInvoiceLine]]</td><td>Get the array of lines making up the batch credit note. <br><br> The lines have to be from the same customer. <br><br> There is no limit to the number of lines that can be added to a batch credit note.</td><td><ul></ul></td></tr>