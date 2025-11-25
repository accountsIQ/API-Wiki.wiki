This structure represents a transaction.

## WSTransactionModification

`WSTransactionModification members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr><td>AccountID</td><td>Int32</td><td>The unique account ID (customer or supplier) if any, otherwise 0</td></tr>
<tr><td>AccountCode</td><td>String</td><td>The unique account code (customer or supplier) if any, otherwise blank/null.</td></tr>
<tr><td>Ledger</td><td>LedgerType</td><td>Sales|Purchases|Null. Sales indicates a customer, Purchases a supplier.</td></tr>
<tr><td>TransactionType</td><td>String</td><td>Type of the transaction. Please see [[TransactionTypes]] for the list of short names.</td></tr>
<tr><td>CurrencyCode</td><td>String</td><td>Type of the transaction. Please see [[TransactionTypes]] for the list of short names.</td></tr>
<tr><td>TransactionID</td><td>Int32</td><td>Unique transaction identifier</td></tr>
<tr><td>InternalNumber</td><td>String</td><td>Internal number of the transaction. This can be the invoice number or the credit journal number etc. Unique per transaction type.</td></tr>
<tr><td>ExternalReference</td><td>String</td><td>Transaction external reference</td></tr>
<tr><td>TransactionDate</td><td>DateTime</td><td>Contains the transaction date.</td></tr>
<tr><td>FinancialYear</td><td>Int32</td><td>Contains the financial year in which the transaction falls. It may be different from the calendar year.</td></tr>
<tr><td>PeriodNumber</td><td>Int32</td><td>Contains the period number (starting from 1) in which the transaction falls. It may be different from the month number, depending on the financial year start/end.</td></tr>
<tr><td>PeriodName</td><td>Int32</td><td>Contains the period name in which the transaction falls. It may be different from the month name, depending on the financial year start/end.</td></tr>
<tr><td>PeriodDate</td><td>Decimal</td><td>Contains the period date in which the transaction falls.</td></tr>
<tr><td>CreationDate</td><td>DateTime</td><td>Physical date in which the system received the transaction.</td></tr>
<tr><td>CurrencyCode</td><td>String</td><td>Currency code for the control line. Only valid for debtors and creditors transactions.</td></tr>
<tr><td>LineDetails</td><td>[[WSTransactionDetail]][]</td><td>Contains the list of lines making up the different movements inside the transaction.</td>
<tr><td>CreatedBy</td><td>String</td><td>Get the unique identifier of the user who created the Invoice.</td></tr></tr>
</table>

The following fields are part of the same structure but only make sense for creditors or debtors transaction (with a non-0 account ID):

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>AccountCode</td><td>String</td><td>The customer or supplier code, if any.</td></tr>
<tr><td>IsBatchInvoiceOrNote</td><td>Boolean</td><td>True if the transaction is a sales/purchases batch invoice/credit note.</td></tr>
<tr><td>InvoiceID</td><td>Int32</td><td>Set to the product invoice/note unique ID if the transaction is the result of a product invoice/credit note posting. Otherwise 0.</td></tr>
<tr><td>ControlAmount</td><td>Decimal</td><td>If set, it contains the amount of the control line. Only valid for debtors and creditors transactions.</td></tr>
<tr><td>OutstandingAmount</td><td>Decimal</td><td>If set, it contains the amount outstanding on the transaction. Only valid for debtors and creditors transactions.</td></tr>
<tr><td>ControlBCAmount</td><td>Decimal</td><td>If set, it contains the amount of the control line in base currency. Only valid for debtors and creditors transactions.</td></tr>
<tr><td>TransactionBankGLAccountNumber</td><td>String</td><td>If set, it will contain the Account's Bank GL Account Number used at the moment this transaction was posted to the Transactions table. It is more common for Sales Receipt (SR) and Purchase Payment (PP) transactions.</td></tr>
</table>