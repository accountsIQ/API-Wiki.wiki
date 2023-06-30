GetReportStyles will return a list of reports with their name and a list of styles for each report and each style will designate if they are the default style for that report. This method is used to complement the [[GetInvoicePDFByTransactionIDAndReportStyleName]] method, so the list of possible option stles.

## Description
When a PDF sales invoice is required, a transaction can be provided to this function and a PDF sales invoice in a byte array will be returned and then can be saved as a PDF in the style passed in.

# See Also
* [[GetInvoicePDFByTransactionIDAndReportStyleName]]
* [[GetInvoicePDFByTransactionID]]
* [[GetSalesReceiptPDFByTransactionID]]