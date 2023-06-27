The GetInvoicePDFByTransactionID function will return a byte array of a Sales Invoice, that can be saved as a PDF. Purchases Invoices won't work.

## Description
When a PDF sales invoice is required, a transaction can be provided to this function and a PDF sales invoice in a byte array will be returned and then can be saved as a PDF.

## Declaration

### `C#` 

```c#
public WSResult2<Byte[]> GetInvoicePDFByTransactionID(String token, Int32 transactionID)
```


### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>transactionID</td><td>Int32</td><td>The ID of the transaction for the sales invoice you want a PDF for.</td></tr>
</table>

## Example

The following example will generate a invoice in a byte array and save it as a Pdf.

### `C#`

```c#
      Integration ws = new Integration();

      string authToken = ws.Login(entityID, partnerKey, userKey);
      if (authToken != null)
      {
          int salesInvoiceTransactionId = 1486;
          WSResult2OfArrayOfByte response= ws.GetInvoicePDFByTransactionID(authToken, salesInvoiceTransactionId);

          System.IO.File.WriteAllBytes($"SalesInvoice-{salesInvoiceTransactionId}.pdf", response.Result);
      }
```

## See Also

* [[GetSalesReceiptPDFByTransactionID]]
* [[GetInvoicePDFByTransactionIDAndReportStyleName]]