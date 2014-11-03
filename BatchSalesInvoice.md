Sales batch invoice structure. Posts one invoice per invoice line. 

BatchSalesInvoice
BatchSalesInvoice members
Name Type Description Constraints 
CustomerCode String  Get the unique customer code in the system. Cannot be null or empty.
Cannot be longer than 50 characters long.
Must be upper case.
 
Description String  Get/Set the invoice description. Cannot be null.
Cannot be longer than 500 characters long.
 
ExchangeRate Decimal  Get/Set the exchange rate between the customer currency and the base currency. 
 Cannot be 0 or negative.
 
ExternalReference String  Get/Set the invoice external reference. Cannot be null.
Cannot be longer than 50 characters long.
 
InvoiceDate DateTime  Get/Set the invoice date.  
Lines BatchSalesInvoiceLine  Get the array of lines making up the batch invoice. The lines have to be from the same customer. 

There is no limit to the number of lines that can be added to a batch invoice.