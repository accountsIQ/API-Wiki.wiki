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
</li><li>SalesDebitJournal: customer debit journal</li><li>SalesCreditJournal: customer credit journal</li><li>SalesReceipt: customer receipt</li></ul></td></tr><ul></ul></td></tr>
<li>SalesRefund: customer receipt</li></ul></td></tr><ul></ul></td></tr>


SalesRefund: customer refund
PurchasesInvoice: supplier product invoice
PurchasesDebitNote: supplier product debit note
PurchasesDebitJournal: supplier debit journal
PurchasesCreditJournal: supplier credit journal
PurchasesPayment: supplier payment
PurchasesRefund: supplier refund
BankCredit: bank credit journal
BankDebit: bank debit journal
BankReceipt: bank receipt
BankPayment: bank payment
BankTransfer: transfer between two banks
GeneralJournal: movement between any two general journal accounts
Accrual: general ledger accrual
PrePayment: general ledger pre-payment
StockTransfer: stock transfer with movmement between stock accounts
SalesCurrencyFluctuation: customer currency gain/loss
PurchasesCurrencyFluctuation: supplier currency gain/loss
YearEndTransaction: year end transactions
SalesDiscount: customer discount on receipt
PurchasesDiscount: supplier discount on payment
