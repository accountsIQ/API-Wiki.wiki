GetReportStyles will return a list of reports with their name and a list of styles for each report and each style will designate if they are the default style for that report. This method is used to complement the [[GetInvoicePDFByTransactionIDAndReportStyleName]] method, so the list of possible option stles.

## Description
When a PDF sales invoice is required, a transaction can be provided to this function and a PDF sales invoice in a byte array will be returned and then can be saved as a PDF in the style passed in.

## Declaration

### `C#` 

```c#
public WSResult2<Byte[]> GetInvoicePDFByTransactionIDAndReportStyleName(String token, Int32 transactionID)
```


### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>transactionID</td><td>Int32</td><td>The ID of the transaction for the sales invoice you want a PDF for.</td></tr>
<tr><td>reportStyleName</td><td>string</td><td>The style of the report requested.</td></tr>
</table>

## Example

The following example will generate a invoice in a byte array and save it as a Pdf in the style passed in the request.

### `C#`

```c#
      Integration ws = new Integration();

      string authToken = ws.Login(entityID, partnerKey, userKey);
      if (authToken != null)
      {
          int salesInvoiceTransactionId = 1486;
          string reportStyleName = "Test Style";
          WSResult2OfArrayOfByte response= ws.GetInvoicePDFByTransactionIDAndReportStyleName(authToken, salesInvoiceTransactionId, reportStyleName);

          System.IO.File.WriteAllBytes($"SalesInvoice-{salesInvoiceTransactionId}.pdf", response.Result);
      }
```

# See Also
* [[GetInvoicePDFByTransactionIDAndReportStyleName]]
* [[GetInvoicePDFByTransactionID]]
* [[GetSalesReceiptPDFByTransactionID]]