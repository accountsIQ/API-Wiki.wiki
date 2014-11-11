Transaction are the representation of movements between General Ledger accounts.

## Transaction

`Transaction members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>Lines</td><td>TransactionLine[]</td><td>Get an array of transaction line that make the transaction.
</td><td><ul></ul></td></tr>
<tr><td>ControlLine</td><td>TransactionLine</td><td>For a customer or supplier transaction, returns the control line.</td><ul></ul></td></tr>
<tr><td>IsOutstanding</td><td>Boolean</td><td>Get a flag indicating whether the transaction is outstanding or not.</td><td><ul></ul></td></tr>
<tr><td>OutstandingAmount</td><td>Decimal</td><td>For customer and supplier allocatable transaction, return the non allocated amount of the transaction.</td><td>
<tr><td>TransactionID</td><td>Int32</td><td>Get the unique transaction identifier.</td><td><ul></ul></td></tr><ul></ul></td></tr>
<tr><td>TransactionKind</td><td>Kind</td><td>Get the transaction kind:</td><td><ul><li>Unknown</li><li>Sales</li><li>Purchases</li><li>General</li><li>Bank</li><li>Stock</li></ul></td></tr><ul></ul></td></tr>
<tr><td>TransactionType</td><td>TransactionType</td><td>Get the transaction kind:</td><td><ul><li>Unknown:the system could not determine the type of transaction. It is a good indication that the transaction is broken.</li><li>SalesInvoice: customer product invoice</li><li>SalesCreditNote: customer product credit note
</li><li>SalesDebitJournal: customer debit journal</li><li>SalesCreditJournal: customer credit journal</li>
</li><li>SalesReceipt: customer receipt</li><li>SalesRefund: customer refund</li>
<li>PurchasesInvoice: supplier product invoice</li><li>PurchasesDebitNote: supplier product debit note</li>
<li>PurchasesDebitJournal: supplier debit journal</li><li>PurchasesCreditJournal: supplier credit journal</li>
<li>PurchasesPayment: supplier payment</li><li>PurchasesRefund: supplier refund</li>
<li>BankCredit: bank credit journal</li><li>BankDebit: bank debit journal</li>
<li>BankReceipt: bank receipt</li><li>BankPayment: bank payment</li>
<li>BankTransfer: transfer between two banks</li><li>GeneralJournal: movement between any two general journal accounts</li>
<li>Accrual: general ledger accrual</li><li>PrePayment: general ledger pre-payment</li>
<li>StockTransfer: stock transfer with movement between stock accounts</li><li>SalesCurrencyFluctuation: customer currency gain/loss</li>
<li>PurchasesCurrencyFluctuation: supplier currency gain/loss</li><li>YearEndTransaction: year end transactions</li>
<li>SalesDiscount: customer discount on receipt</li><li>PurchasesDiscount: supplier discount on payment</li>
