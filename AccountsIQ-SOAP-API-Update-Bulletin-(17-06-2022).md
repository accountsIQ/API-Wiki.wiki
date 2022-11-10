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
                     <h3>New Method - <a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateGeneralJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="1">CreateGeneralJournalGetBackTransactionID</a></h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>This method works exactly like <a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateGeneralJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="2">CreateGeneralJournal</a> however, it will return the created transaction IDs when needed for further processing. CreateGeneralJournalGetBackTransactionID.</p>
                     <p><b>Examples: </b>Use this new method when creating a General Journal and the transaction ID is required for further processing, similarly to PostSalesCreditJournalGetBackTransactionID </p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>A New field, AccountCode added to Invoice object</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>We have added the AccountCode in the <a href="https://github.com/accountsIQ/API-Wiki/wiki/Invoice" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="3">Invoice</a> object returned along the AccountID which was already present.</p>
                     <p><b>Examples: </b>Now, after calling <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetInvoice" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="4">GetInvoice</a>, you could directly call <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetCustomer" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="5">GetCustomer</a> or <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetSupplier" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="6">GetSupplier</a> providing this new value returned, saving one API call to find it by using its AccountID, as you would have done before. </p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>Departments/BI Codes created with leading and trailing tabs or white spaces</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Bugfix </p>
                     <p>Before this fix, leading and trailing tabs and spaces were included on the ID when creating a Department/BI Code (<a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateDepartment" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="7">CreateDepartment</a>). Now they'll be removed and not stored in the Database.</p>
                     <p><b>Examples: </b>This caused issues for some integrations when copying and pasting IDs from an Excel spreadsheet or other source, where tabs or white spaces would be unknowingly added and would cause issues later when they tried to search or use these IDs. </p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>Issue when Saving an Invoice, Order or Quote with a long Payment Method ID</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>Normalised the Payment Method ID data type across the system.</p>
                     <p><b>Examples: </b>When sending a long 'PaymentMethodID' in the Invoice object, the value is truncated and an exception thrown. The field will now be saved as expected without issue. </p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>Missing journal validations implemented</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Bugfix </p>
                     <p>Ensure that an <a href="https://github.com/accountsIQ/API-Wiki/wiki/WSLedgerJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="8">Account code</a> exists before allowing it to be saved on any of the posting web methods. Ensure that a <a href="https://github.com/accountsIQ/API-Wiki/wiki/WSLedgerJournalLine" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="9">GL Account</a> on journal lines are not of type control when using posting web methods. </p>
                     <p><b>Examples: </b>These methods were allowing non-existent accounts and Control GL accounts to be processed and causing more issues later on and threw exceptions. These issues should not cause these more problems down the line in the process. </p>
                     <p>Affected methods or classes: </p>
                     <ul>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesCreditJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="10">PostPurchasesCreditJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesCreditJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="11">PostPurchasesCreditJournalGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesDebitJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="12">PostPurchasesDebitJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesDebitJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="13">PostPurchasesDebitJournalGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesCreditJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="14">PostSalesCreditJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesCreditJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="15">PostSalesCreditJournalGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesDebitJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="16">PostSalesDebitJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesDebitJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="17">PostSalesDebitJournalGetBackTransactionID</a></li>
                     </ul>
                     <p></p>
                     <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                  </li>
               </ul>
               <p style="margin-bottom:30px">For any questions, feedback or if you wish to unsubscribe from this mailing list, please email us at <a href="mailto:integration@accountsiq.com" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="18">integration@accountsiq.com</a> </p>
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