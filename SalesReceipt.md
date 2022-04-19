`SalesReceipt` are transaction created when a customer produce a payment for a service or a set of goods.

## SalesReceipt

`SalesReceipt members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>BankAccountCode</td><td>String</td><td>Required. Get/Set the bank account code the receipt is going to go to.</td><td><ul></ul></td></tr>
<tr><td>CustomerCode</td><td>String</td><td>Required. Get/Set the customer code from who the receipt is.</li></td><td><ul></ul></td></tr>
<tr><td>CheckReference</td><td>String</td><td>Required. Get/Set the check reference/external reference of the transaction.</td><td><ul></ul></td></tr>
<tr><td>PaymentAmount</td><td>Decimal</td><td>Required. Get/Set the check payment amount.</td><td><ul><li>Cannot be negative or 0</li></ul></td></tr> 
<tr><td>PaymentDate</td><td>DateTime</td><td>Required. Get/Set the check payment amount.</td><td><ul></ul></td></tr>
<tr><td>ExchangeRate</td><td>Decimal</td><td>Required. Get/Set the exchange rate between the customer's currency and the system base currency.</td><td><ul><li>Cannot be negative or 0</li></ul></td></tr>
<tr><td>BankExchangeRate</td><td>Decimal</td><td>Required. Get/Set the exchange rate between the customer's bank's currency and the system base currency.</td><td><ul><li>Cannot be negative or 0</li></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Required. Get/Set the check description.</td><td><ul><li>Cannot be longer than 500 characters.</li></ul></td></tr>
<tr><td>LodgmentNumber</td><td>String</td><td>Not Required. Get/Set the receipt lodgment number if it is part of a lodgment.</td><td><ul><li>Cannot be more than 50 characters long</li></ul></td></tr>
