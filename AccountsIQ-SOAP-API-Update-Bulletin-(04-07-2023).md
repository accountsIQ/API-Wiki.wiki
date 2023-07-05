<td align="center" style="padding:0">
   <table role="presentation" style="width:94%; max-width:750px; border:none; border-spacing:0; text-align:left; font-family:Arial,sans-serif; font-size:16px; line-height:22px; color:#363636">
      <tbody>
         <tr>
            <td style="padding:0px 30px 30px 30px; background-color:#ffffff">
               <h1 style="color:#162C5E; margin-top:10px; margin-bottom:16px; font-size:26px; line-height:32px; font-weight:bold; letter-spacing:-0.02em">Welcome to the API update bulletin! </h1>
               <p style="margin:0">You are receiving this as a registered user on our API who has opted in during your initial setup. This bulletin will notify you of any changes, additions and bug fixes made to the API in general. <br aria-hidden="true"><br aria-hidden="true">These changes should not affect existing integrations. An update will only be required if you wish to take advantage of the new methods or fields added, unless otherwise stated. <br aria-hidden="true"><br aria-hidden="true">Please refer to the <a href="https://github.com/accountsIQ/API-Wiki/wiki" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="0">API wiki</a> for more details on the API, and contact us if you require a Postman Collection to be sent to you. <br aria-hidden="true"></p>
            </td>
         </tr>
         <tr>
            <td style="padding:0px 30px 0px 30px; font-size:0; background-color:#ffffff; border-bottom:1px solid #f0f0f5; border-color:rgba(201,201,207,.35)">
               <br aria-hidden="true">
               <div style="display: inline-block; width: 100%; vertical-align: top; font-family: Arial, sans-serif, serif, EmojiFont; font-size: 16px; line-height: 22px; color: rgb(54, 54, 54);">
                  <h2>Changes are:</h2>
                  <ul>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>Added new field - Revised budget to GetTrialBalanceForPeriod</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetTrialBalanceForPeriod" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="1">GetTrialBalanceForPeriod</a> API method returns <a href="https://github.com/accountsIQ/API-Wiki/wiki/WSBalance" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="2">WSBalance</a>, this will now include OverallRevisedBudgetPeriodMovement and OverallRevisedBudgetBalance. WSBalance also includes a object called <a href="https://github.com/accountsIQ/API-Wiki/wiki/WSDepartmentBalance" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="3">WSDepartmentBalance</a> that now also includes OverallRevisedBudgetPeriodMovement and OverallRevisedBudgetBalance per department</p>
                        <p><b>Note: </b>The need to see revised budget was requested from one of our customers to match watch they were seeing on the front end. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>Update Field requirement - Allow the external reference to be empty</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p>You will not be required to provide the external reference in the <a href="https://github.com/accountsIQ/API-Wiki/wiki/Order" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="4">Order</a> object, when calling <a href="https://github.com/accountsIQ/API-Wiki/wiki/SaveOrder" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="5">SaveOrder</a> and <a href="https://github.com/accountsIQ/API-Wiki/wiki/SaveOrderGetBackOrderID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="6">SaveOrderGetBackOrderID</a></p>
                        <p><b>Note: </b>There was some confusion with one of our integrators as the front-end allows the field to be empty but the API was not allowing this. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>Added new query filter to GetOrdersBy: FromLastModifiedDateInUTC</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrdersBy" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="7">GetOrdersBy</a> parameter <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrdersBy" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="8">WSGetInvoicesByQuery</a> will now accept FromLastModifiedDateInUTC as a filter, allowing you to easily only get orders that have changed on/after the date specified.</p>
                        <p><b>Example: </b>You need to retrieve only the orders that have changed and ignore records that are unmodified after a certain date. You can pass this new filter FromLastModifiedDateInUTC and only get back the orders which have changed on/after the specified date. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>Added new field - OrderNumber to GetOrdersBy and GetOrdersByPaged</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrdersBy" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="9">GetOrdersBy</a> and <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrdersByPaged" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="10">GetOrdersByPaged</a> will now return OrderNumber in <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrdersByPaged" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="11">WSGetOrdersByQuery</a> </p>
                        <p><b>Note: </b>When getting orders you can now read the order number directly. This may be useful to match or sort the orders, and to store it locally for further reference. Note that this field is not immutable. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>Added new field - LastReconciledDate to GetBankAccountBalance</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetBankAccountBalance" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="12">GetBankAccountBalance</a> will now return the Last reconciled date.</p>
                        <p><b>Note: </b>The field will contain the latest date where a user has reconciled the bank transaction against bank statement in the system. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>New Method added - GetInvoicePDFByTransactionIDAndReportStyleName</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetInvoicePDFByTransactionIDAndReportStyleName" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="13">GetInvoicePDFByTransactionIDAndReportStyleName</a> will allow you to get invoice PDF with a style of your choice </p>
                        <p><b>Note: </b>The style of the report can be changed if a different one is required. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>New Method added - GetReportStyles</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetReportStyles" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="14">GetReportStyles</a> will return a list of reports with their name and a list of styles for each report and each style will designate if they are the default style for that report. </p>
                        <p><b>Note: </b>This method is used to complement the <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetInvoicePDFByTransactionIDAndReportStyleName" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-linkindex="15">GetInvoicePDFByTransactionIDAndReportStyleName</a> method, as this method requires a style name that exists as a parameter. </p>
                     </li>
                  </ul>
                  <p style="margin-bottom:30px">For any questions, feedback or if you wish to unsubscribe from this mailing list, please email us at <a href="mailto:integration@accountsiq.com" data-linkindex="16">integration@accountsiq.com</a> </p>
               </div>
            </td>
         </tr>
         <tr>
            <td style="padding:15px; text-align:center; font-size:12px; background-color:#404040; color:#cccccc">
               <p style="margin:0; font-size:14px; line-height:20px; color:#cccccc">® 2023 AccountsIQ, Integration Team <br aria-hidden="true"></p>
            </td>
         </tr>
      </tbody>
   </table>
</td>