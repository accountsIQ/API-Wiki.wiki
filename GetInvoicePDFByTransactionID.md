The CreateBatchPurchasesDebitNote function post a purchases batch debit note to the transaction table. 

## Description

 * A purchases batch debit note directly post transactions to the transaction table. The postings are as follow: 
 * One Net line for each batch purchases debit note line, hitting the specified GL account of each line
 * One VAT line for each batch purchases debit note line, hitting the default Purchases VAT control account (as specified in the Required account list)
 * One balancing control line per purchases batch debit note hitting the debitors control specified on the supplier account.

## Declaration

### `C#` 

```c#
public WSResult2<Byte[]> GetInvoicePDFByTransactionID(String token, Int32 transactionID)
```


### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>transactionID</td><td>Int32</td><td>The ID of the transaction for the invoice you want a PDF of.</td></tr>
</table>

## Example

The following example will generate a invoice in a byte array and save it as a Pdf.

### `C#`

```c#

```


