## WSSundryReceiptPayment

This represent a single sundry receipt or payment to be created into the system.

The following table presents the different properties available on class.

<table>
<tr><th>Property</th><th>Type</th><th>Description</th></tr>
<tr><td>BankAccountCode</td><td>String</td><td><br>The bank account from which the movement will be based. This must be a valid pre-existing GL bank type account code.</td></tr>
<tr><td>ExternalReference</td><td>String</td><td>External reference used for filing. 50 characters maximum.</td>
<tr><td>DepartmentID</td><td>String</td><td><br>Optional department ID. If present, must be a valid department existing in the company.</td></tr>
<tr><td>Description</td><td>String</td><td>Transaction description. 500 characters maximum.</td>
<tr><td>ExchangeRate</td><td>Decimal</td><td><br>Bank currency to base currency exchange rate. Should be 1 for base currency banks.</td></tr>
<tr><td>GLAccountCode</td><td>String</td><td><br>The movement will happen between the bank GL code and this GL code (optionnaly including a tax GL Code). This must be a valid pre-existing GL Posting type account code.</td></tr>
<tr><td>LodgmentNumber</td><td>String</td><td><br>Optional lodgement number. If it is there then it will be used to group transactions together for bank reconciliation purposes.</td></tr>
<tr><td>TaxID</td><td>String</td><td><br>Optional tax code. If the tax code is present, it must be a pre-existing valid tax code. If the tax ID is present, then the tax rate and the tax amount must be present too.</td></tr>
<tr><td>TaxAmount</td><td>Decimal</td><td><br>Optional tax amount. If the tax rate is present, then the tax ID and the tax rate must be present too.</td></tr>
<tr><td>TaxRate</td><td>Decimal</td><td><br>Optional tax rate. If the tax rate is present, then the tax ID and the tax amount must be present too. The tax rate should be between 0 &lt; 1 with 10% between represented as 0.1</td></tr>
<tr><td>TransactionDate</td><td>DateTime</td><td>The date the transaction must be recorded for.</td>
<tr><td>Value</td><td>Decimal</td><td><br>Value of the transaction. The sign decides of the type between a bank receipt or payment.</td></tr>
</table>
