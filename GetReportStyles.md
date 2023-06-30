GetReportStyles will return a list of reports with their name and a list of styles for each report and each style will designate if they are the default style for that report. 

## Description
This method is used to complement the [[GetInvoicePDFByTransactionIDAndReportStyleName]] method, so the list of possible option styles that can be used is known.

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
      <td>Name of the report that the style are linked to</td>
      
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