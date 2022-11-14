<td align="center" style="padding:0">
   <table role="presentation" style="width:94%; max-width:750px; border:none; border-spacing:0; text-align:left; font-family:Arial,sans-serif; font-size:16px; line-height:22px; color:#363636">
      <tbody>
         <tr>
            <td style="padding:0px 30px 30px 30px; background-color:#ffffff">
               <h1 style="color:#162C5E; margin-top:10px; margin-bottom:16px; font-size:26px; line-height:32px; font-weight:bold; letter-spacing:-0.02em">Welcome to the API update bulletin! </h1>
               <p style="margin:0">You are receiving this as a registered user on our API who has opted in during your initial setup. This bulletin will notify you of any changes, additions and bug fixes made to the API in general. <br aria-hidden="true"><br aria-hidden="true">These changes will not affect existing integrations. An update will only be required if you wish to take advantage of the new methods or fields added, unless otherwise stated. <br aria-hidden="true"><br aria-hidden="true">Please refer to the <a href="https://github.com/accountsIQ/API-Wiki/wiki" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="0">API wiki</a> for more details on the API, and contact us if you require a Postman Collection to be sent to you. <br aria-hidden="true"></p>
            </td>
         </tr>
         <tr>
            <td style="padding:0px 30px 0px 30px; font-size:0; background-color:#ffffff; border-bottom:1px solid #f0f0f5; border-color:rgba(201,201,207,.35)">
               <br aria-hidden="true">
               <div style="display: inline-block; width: 100%; vertical-align: top; font-family: Arial, sans-serif, serif, EmojiFont; font-size: 16px; line-height: 22px; color: rgb(54, 54, 54);">
                  <h2>Changes are:</h2>
                  <ul>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>Validate Account's Type based on Document Ledger passed</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Bugfix </p>
                        <p>When creating a Sales Ledger document, we were not validating that the AccountID being passed was in fact a Customer - same case for the Purchases side not checking that you are passing a Supplier AccountID.</p>
                        <p><b>Examples: </b>One of our integrators had his AccountIDs mixed up and was creating Sales Invoices for Suppliers, and Purchase Invoice for Customers, leading to further errors down the line in their entity. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>New fields, RegistrationNumber and TaxRegistrationNumber added to the object returned by GetCompanyInformation</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p>RegistrationNumber and TaxRegistrationNumber have been added to <a href="https://github.com/accountsIQ/API-Wiki/wiki/WSCompanyInformation" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="1">WSCompanyInformation</a> class returned by the method <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetCompanyInformation" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="2">GetCompanyInformation</a>.</p>
                        <p><b>Examples: </b>Some information from the Company Details &amp; Settings screen was not being returned by the API. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>Better error message when Saving Invoices without sending mandatory fields.</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p>If you are missing the OpeningStockGLAccountCode field in the request you'll now receive the error message 'Line x ITEMDEFAULTS_STOCK_GL_ACCOUNT_CODE_IS_INVALID'.</p>
                        <p><b>Examples: </b>This was a common error and pretty frustrating to solve since the API was returning the same error message for 2 fields if they were missing in the request: GLAccountCode and OpeningStockGLAccountCode. Now you should be able to spot the issue without a misleading error returned. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>New API method - <a href="https://github.com/accountsIQ/API-Wiki/wiki/AddAnalysisCode" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="3">AddAnalysisCode</a></h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p>Following feedback from various API Integrators, we are now providing a method to add a new Analysis Dimension/Code to one of the 6 Analysis Groups (A1, A2, A3, A4, A5 or A6). The new <a href="https://github.com/accountsIQ/API-Wiki/wiki/AddAnalysisCode" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="4">AddAnalysisCode</a> method will receive a groupID with the new analysis code to be added to it. If you want to double check your groupIDs for your entity you could call <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAnalysisDimensionSetup" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="5">GetAnalysisDimensionSetup</a></p>
                        <p><b>Examples: </b>If you need P&amp;L Report available by Supplier/Customer, you'll have to set up a new Dimension in your BI Code for this new account. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>New API method - <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllocationsBetweenWithCreationDate" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="6">GetAllocationsBetweenWithCreationDate</a></h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p>The new method will return records based on the Allocation's Creation Date recorded by the system at the moment the action happened, rather than looking at the Transaction Date inputted by the user.</p>
                        <p><b>Examples: </b>An integrator was trying to use <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllocationsBetween" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="7">GetAllocationsBetween</a> to look for new allocations in the Sales/Purchases ledger with the idea that when an allocation happens I get the balance for the Customer/Supplier to write back to a third party system (for a CRM, to comply with their credit control requirements) but that was not the case since this method looks at the Transaction Date entered by the user, which can be set to any date in past or future. Another good scenario where this will come handy is when you need to poll for allocation changes and to do progressive data loading. </p>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>New API methods related to Customer and Supplier Contact Information</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p>An Integrator expressed the necessity to retrieve the Supplier and Customer Contact Information, which was not being exposed through the API.</p>
                        <p><b>Examples: </b>When tracking invoices for a specific Customer or Supplier, you want to allow your users to select which recipients should be used for automated tracking, as well as escalated tracking and CC'ing other recipients. </p>
                        <p>Affected methods or classes: </p>
                        <ul>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetCustomerContacts" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="8">GetCustomerContacts</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllCustomerContacts" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="9">GetAllCustomerContacts</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetSupplierContacts" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="10">GetSupplierContacts</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllSupplierContacts" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="11">GetAllSupplierContacts</a></li>
                        </ul>
                        <p></p>
                        <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>New fields, AccountID, AccountCode, AllocationUserId and AllocationCreationDate have been added to the objects returned by Get Allocations methods</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p>AccountID and AccountCode have been added to <a href="https://github.com/accountsIQ/API-Wiki/wiki/WSAllocationTransactionDTO" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="12">WSAllocationTransactionDTO</a> class. AllocationUserId and AllocationCreationDate have been added to <a href="https://github.com/accountsIQ/API-Wiki/wiki/WSAllocationEntryDTO" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="13">WSAllocationEntryDTO</a> class.</p>
                        <p><b>Examples: </b>Now it will be easier for Integrators to identify which account (ID and Code) was involved in any allocation, as well as the unique identifier in the system of the user who did the allocation and what was the exact moment the record was created in the system. </p>
                        <p>Affected methods or classes: </p>
                        <ul>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllocationsByTransactionId" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="14">GetAllocationsByTransactionId</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllocationsBetween" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="15">GetAllocationsBetween</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllocationsBetweenWithCreationDate" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="16">GetAllocationsBetweenWithCreationDate</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllocationsForTransactionsCreatedBetween" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="17">GetAllocationsForTransactionsCreatedBetween</a></li>
                        </ul>
                        <p></p>
                        <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>New field, TransactionBankGLAccountNumber added to WSTransactionSummary</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                        <p>TransactionBankGLAccountNumber has been added to <a href="https://github.com/accountsIQ/API-Wiki/wiki/WSTransactionSummary" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="18">WSTransactionSummary</a> class.</p>
                        <p><b>Examples: </b>One of our integrators needed to extract a Payments Report and the Bank Account associated to the Purchase Payment was missing from our transaction methods. </p>
                        <p>Affected methods or classes: </p>
                        <ul>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetTransactionsBy" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="19">GetTransactionsBy</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetTransactionsByExternalReference" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="20">GetTransactionsByExternalReference</a></li>
                        </ul>
                        <p></p>
                        <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                     </li>
                     <li style="margin:20px 0px 30px 0px">
                        <h3>Validate BI Codes correctly in some methods</h3>
                        <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Bugfix </p>
                        <p>We've received reports of Purchases/Sales Credit and Debit Journals sent through the API and letting invalid BI code be registered against them, instead of rejecting them.</p>
                        <p><b>Examples: </b>One of our integrators was calling PostPurchasesCreditJournalGetBackTransactionID and passing an invalid BI Code in the request. The API was creating the record and saving the invalid value. </p>
                        <p>Affected methods or classes: </p>
                        <ul>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesCreditJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="21">PostPurchasesCreditJournal</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesCreditJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="22">PostPurchasesCreditJournalGetBackTransactionID</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesDebitJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="23">PostPurchasesDebitJournal</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesDebitJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="24">PostPurchasesDebitJournalGetBackTransactionID</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesCreditJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="25">PostSalesCreditJournal</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesCreditJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="26">PostSalesCreditJournalGetBackTransactionID</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesDebitJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="27">PostSalesDebitJournal</a></li>
                           <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesDebitJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="28">PostSalesDebitJournalGetBackTransactionID</a></li>
                        </ul>
                        <p></p>
                        <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                     </li>
                  </ul>
                  <p style="margin-bottom:30px">For any questions, feedback or if you wish to unsubscribe from this mailing list, please email us at <a href="mailto:integration@accountsiq.com" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="29">integration@accountsiq.com</a> </p>
               </div>
            </td>
         </tr>
         <tr>
            <td style="padding:15px; text-align:center; font-size:12px; background-color:#404040; color:#cccccc">
               <p style="margin:0; font-size:14px; line-height:20px; color:#cccccc">® 2022 AccountsIQ, Integration Team <br aria-hidden="true"></p>
            </td>
         </tr>
      </tbody>
   </table>
</td>