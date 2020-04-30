`PurchasePayment` are transactions created when a customer produce a payment for a service or a set of goods.

## PurchasePayment

`Project members`

<table>
<tr><th>Name </th><th>Type</th><th>Mandatory</th><th>Description</th><th>Constraints</th></tr>
<tr><td>ProjectCode</td><td>String</td><td>Yes</td><td>This is the unique identifier of a project within the system.</td><td><ul><li>Must be unique</li></ul></td></tr>
<tr><td>BankExchangeRate</td><td>Decimal</td><td>Get/Set the exchange rate between the supplier's bank's currency and the system base currency.</td><td><ul><li>Cannot be negative or 0</li></ul></td></tr>
<tr><td>CheckReference</td><td>String</td><td>Get/Set the check reference.</td><td><ul></ul></td></tr>
<tr><td>SupplierCode</td><td>String</td><td>Get/Set the supplier code from who the receipt is.</td><td><ul></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the check description.</td><td><ul><li>Cannot be longer than 250 characters.</li></ul></td></tr> 
<tr><td>ExchangeRate</td><td>Decimal</td><td>Get/Set the exchange rate between the supplier's currency and the system base currency.</td><td><ul><li>Cannot be negative or 0</li></ul></td></tr>
<tr><td>PaymentAmount</td><td>Decimal</td><td>Get/Set the check payment amount.</td><td><ul><li>Cannot be negative or 0</li></ul></td></tr>
<tr><td>PaymentDate</td><td>DateTime</td><td>Get/Set the check payment date.</td><td><ul></ul></td></tr>