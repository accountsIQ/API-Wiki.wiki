<table role="presentation" style="width:94%; max-width:750px; border:none; border-spacing:0; text-align:left; font-family:Arial,sans-serif; font-size:16px; line-height:22px; color:#363636">
   <tbody>
      <tr>
         <td style="padding:0px 30px 30px 30px; background-color:#ffffff">
            <h1 style="color:#162C5E; margin-top:10px; margin-bottom:16px; font-size:26px; line-height:32px; font-weight:bold; letter-spacing:-0.02em">Welcome to the API update bulletin! </h1>
            <p style="margin:0">You are receiving this as a registered user on our API who has opted in during your initial setup. This bulletin will notify you of any changes, additions and bug fixes made to the API in general. <br aria-hidden="true"><br aria-hidden="true">These changes should not affect existing integrations. An update will only be required if you wish to take advantage of the new methods or fields added, unless otherwise stated. <br aria-hidden="true"><br aria-hidden="true">Please refer to the <a href="https://github.com/accountsIQ/API-Wiki/wiki" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="0">API wiki</a> for more details on the API, and contact us if you require a Postman Collection to be sent to you. <br aria-hidden="true"></p>
         </td>
      </tr>
      <tr>
         <td style="padding:0px 30px 0px 30px; font-size:0; background-color:#ffffff; border-bottom:1px solid #f0f0f5; border-color:rgba(201,201,207,.35)">
            <br aria-hidden="true">
            <div style="display: inline-block; width: 100%; vertical-align: top; font-family: Arial, sans-serif, serif, EmojiFont; font-size: 16px; line-height: 22px; color: rgb(54, 54, 54);">
               <h2>Changes are:</h2>
               <ul>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>Reject Inactive BI Codes/Departments</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Bugfix </p>
                     <p>Some methods receiving BI Codes/Departments IDs were not checking for inactive records correctly, causing invalid values to be registered against different transactions, such as Invoices, Orders, Credit Notes, etc.</p>
                     <p><b>Examples: </b>One of our integrators had item invoices submitted through a 3rd party system, which included inactive BI Codes for the invoice lines. However, the invoices were created successfully. </p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>New property, ExchangeRate, has been added to the different Get Transactions methods</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>Exchange Rate is now returned in the lines, and all of the 4 methods return all of the available data in the return objects: <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetTransactionsBy" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="1">GetTransactionsBy</a>, <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetTransactionsByExternalReference" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="2">GetTransactionsByExternalReference</a>, <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetTransactionsModifiedBy" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="3">GetTransactionsModifiedBy</a>, <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetTransactionsCreatedByAccountBetween" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="4">GetTransactionsCreatedByAccountBetween</a>.</p>
                     <p><b>Examples: </b>Some integrators reported that the exchange rate property was missing from the response of some API calls related to transactions. </p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>New API method - <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrdersByPaged" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="5">GetOrdersByPaged</a></h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>This new method will work similarly to GetTransactionsBy, which returns pages of 10k rows max. The existing method GetOrdersBy doesn't implement paging, which was causing the entire data set of Orders filtered by the query to be returned.</p>
                     <p><b>Examples: </b>Some clients with a massive amount of orders were experiencing issue calling GetOrdersBy as their query was too broad, making the API to try and return all the rows in their database table, which was causing a timing-out and returning NULL instead. </p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>New API method - <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetSalesReceiptPDFByTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="6">GetSalesReceiptPDFByTransactionID</a></h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>A byte array of a Sales Receipt will be returned, which can be saved as a PDF. Purchases Ledger won't work.</p>
                     <p><b>Examples: </b></p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>New API method - <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetCurrencyHistory" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="7">GetCurrencyHistory</a></h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>This new method will receive a CurrencyCode and return the historical records of changes for this particular currency.</p>
                     <p><b>Examples: </b></p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>New API methods added - Delete a Customer or Supplier, by its ID or Code.</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>Our External Integrations Team needed a way to delete suppliers and customers, in the same way a user could do from the UI.</p>
                     <p><b>Examples: </b>On occasion when running workflows involving creating customers/suppliers, things can go wrong, resulting in many copies of the same customer/supplier, which will be left in the system without use. </p>
                     <p>Affected methods or classes: </p>
                     <ul>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/DeleteSupplierById" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="8">DeleteSupplierById</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/DeleteSupplierByCode" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="9">DeleteSupplierByCode</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/DeleteCustomerById" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="10">DeleteCustomerById</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/DeleteCustomerByCode" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="11">DeleteCustomerByCode</a></li>
                     </ul>
                     <p></p>
                     <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                  </li>
               </ul>
               <p style="margin-bottom:30px">For any questions, feedback or if you wish to unsubscribe from this mailing list, please email us at <a href="mailto:integration@accountsiq.com" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="12">integration@accountsiq.com</a> </p>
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