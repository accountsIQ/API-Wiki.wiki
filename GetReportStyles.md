GetReportStyles will return a list of reports with their name and a list of styles for each report and each style will designate if they are the default style for that report. This method is used to complement the [[GetInvoicePDFByTransactionIDAndReportStyleName]] method, so the list of possible option stles.

## Description
When a PDF sales invoice is required, a transaction can be provided to this function and a PDF sales invoice in a byte array will be returned and then can be saved as a PDF in the style passed in.

## Declaration

### `C#` 

```c#
public WSResult2<WSReportStyles[]> GetReportStyles(String token, Int32 transactionID)
```


## Parameter List


<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
</table>

### Data Structure
`WSReportStyles members`
<table>
   <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
   </tr>

   <tr>
      <td>ReportName</td>
      <td>String</td>
      <td>Name of the report that styles are linked to</td>
      
   </tr>

   <tr>
      <td>ReportStyles </td>
      <td>List<WSReportStyle></td>
      <td>List of WSReportStyle linked to the report</td>
   </tr>

</table>

`WSReportStyle members`
<table>
   <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
   </tr>

   <tr>
      <td>ReportName</td>
      <td>String</td>
      <td>Name of the report that styles are linked to</td>
      
   </tr>

   <tr>
      <td>StyleName</td>
      <td>string</td>
      <td>Name of the Style. This is the value used when calling [[GetInvoicePDFByTransactionIDAndReportStyleName]]</td>
   </tr>

   <tr>
      <td>DefaultStyle</td>
      <td>Bool</td>
      <td>Designates of the style is the default style for the report.</td>
   </tr>


</table>

# See Also
* [[GetInvoicePDFByTransactionIDAndReportStyleName]]
* [[GetInvoicePDFByTransactionID]]
* [[GetSalesReceiptPDFByTransactionID]]