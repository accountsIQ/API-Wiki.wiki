<table role="presentation" style="width: 94%; max-width: 750px; border: none; border-spacing: 0px; text-align: left; font-family: Arial, sans-serif; font-size: 16px; line-height: 22px; color: rgb(54, 54, 54) !important;">
   <tbody>
      <tr>
         <td valign="middle" align="center" style="background-color: rgb(22, 44, 82) !important;">
            <div style="height:15px; margin:0 auto" aria-hidden="true">&nbsp;</div>
            <div style=""><img data-imagetype="External" src="https://linkprotect.cudasvc.com/url?a=https%3a%2f%2feu1.accountsiq.com%2fsystem%2fmenu%2fimg%2flogo_new.png&amp;c=E,1,VJgLM1odM4KLn_J6OvR5rW-g9tsif7zO2H2P1Jih0Y8SL6zLZU2_94woDzGMw9ifBPAK7aPAIRIh_gGEY0N43ehd4jhUjR5EGn7q0UtZYer2E81J&amp;typo=1" width="300" height="45" alt="AccountsIQ" style="width:250px; max-width:100%; height:auto; border:none; text-decoration:none; display:block; margin-left:auto; margin-right:auto"> </div>
            <div style="height:15px; margin:0 auto" aria-hidden="true">&nbsp;</div>
         </td>
      </tr>
      <tr>
         <td style="padding: 0px 30px 30px; background-color: rgb(255, 255, 255) !important;">
            <h1 style="color: rgb(22, 44, 94) !important; margin-top: 10px; margin-bottom: 16px; font-size: 26px; line-height: 32px; font-weight: bold; letter-spacing: -0.02em;">Welcome to the API update bulletin! </h1>
            <p style="margin:0">You are receiving this as a registered user on our API who has opted in during your initial setup. This bulletin will notify you of any changes, additions and bug fixes made to the API in general. <br aria-hidden="true"><br aria-hidden="true">These changes should not affect existing integrations. An update will only be required if you wish to take advantage of the new methods or fields added, unless otherwise stated. <br aria-hidden="true"><br aria-hidden="true">Please refer to the <a href="https://github.com/accountsIQ/API-Wiki/wiki" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="0">API wiki</a> for more details on the API, and contact us if you require a Postman Collection to be sent to you. <br aria-hidden="true"></p>
         </td>
      </tr>
      <tr>
         <td style="padding: 0px 30px; font-size: 0px; background-color: rgb(255, 255, 255) !important; border-bottom: 1px solid rgba(201, 201, 207, 0.35); border-top-color: rgba(201, 201, 207, 0.35); border-right-color: rgba(201, 201, 207, 0.35); border-left-color: rgba(201, 201, 207, 0.35);">
            <br aria-hidden="true">
            <div style="display: inline-block; width: 100%; vertical-align: top; font-family: Arial, sans-serif, serif, EmojiFont; font-size: 16px; line-height: 22px; color: rgb(54, 54, 54) !important;">
               <h2>Changes are:</h2>
               <ul>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>New API method</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>Following feedback from various API users, we are now providing a method to return individual allocations for a transaction. One popular example would be to figure out when an invoice was paid, for example. The new <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllocationsByTransactionId" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="1">GetAllocationsByTransactionId</a> method retrieves a list of allocations linked to a specific transaction based on its unique transaction ID.</p>
                     <p><b>Examples: </b>Get when an invoice was first paid. Get when an invoice was fully paid. Get the list of invoice transaction IDs and match partial allocation amounts that a payment is offsetting. </p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>New field added to WSAllocationEntryDTO</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>AllocationId has been added to <a href="https://github.com/accountsIQ/API-Wiki/wiki/AllocationTransactionDTO" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="2">WSAllocationEntryDTO</a> class to help better identify allocations that are returned in a list.</p>
                     <p><b>Examples: </b>This is useful when methods like <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllocationsForTransactionsCreatedBetween" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="3">GetAllocationsForTransactionsCreatedBetween</a> or <a href="https://github.com/accountsIQ/API-Wiki/wiki/GetAllocationsBetween" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="4">GetAllocationsBetween</a> are used and there are many allocations to view, but you may need to track down a specific allocation. Previously, the only way to do that was by date but now you can use the ID. </p>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>New fields added to Invoice and Order</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>ExternalApproverName, AuthorUserName and ApprovalStatusName has been added to <a href="https://github.com/accountsIQ/API-Wiki/wiki/Invoice" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="5">Invoice</a> and <a href="https://github.com/accountsIQ/API-Wiki/wiki/Order" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="6">Order</a></p>
                     <p><b>Examples: </b>This will help identify approval user information and the current status of the invoice or order. Any method returning an invoice or an order will have these fields added. </p>
                     <p>Affected methods or classes: </p>
                     <ul>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrdersBy" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="7">GetOrdersBy</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrdersByExternalReference" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="8">GetOrdersByExternalReference</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrdersByCustomerCode" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="9">GetOrdersByCustomerCode</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrdersBySupplierCode" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="10">GetOrdersBySupplierCode</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetOrder" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="11">GetOrder</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetNewSalesOrder" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="12">GetNewSalesOrder</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetNewPurchasesOrder" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="13">GetNewPurchasesOrder</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetInvoiceFromOrder" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="14">GetInvoiceFromOrder</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetInvoice" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="15">GetInvoice</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetNewSalesInvoice" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="16">GetNewSalesInvoice</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetNewSalesInvoices" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="17">GetNewSalesInvoices</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetNewPurchasesInvoice" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="18">GetNewPurchasesInvoice</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetNewPurchasesInvoices" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="19">GetNewPurchasesInvoices</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetInvoicesByExternalReference" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="20">GetInvoicesByExternalReference</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetInvoicesByCustomerCode" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="21">GetInvoicesByCustomerCode</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetInvoicesBySupplierCode" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="22">GetInvoicesBySupplierCode</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/GetInvoicesBy" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="23">GetInvoicesBy</a></li>
                     </ul>
                     <p></p>
                     <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>Validation Added For GL Account Existence</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Bugfix </p>
                     <p>Ensure that a GL Account exists when trying to save invoice lines on Create Batch Purchases or Create Batch Sales web methods.</p>
                     <p><b>Examples: </b>The error before was generic and non-descriptive. It will now return a message similar to this: GL Account {example GL Account} does not exist. The ErrorCode and Status field will not change, only the error message. </p>
                     <p>Affected methods or classes: </p>
                     <ul>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesInvoice" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="24">CreateBatchSalesInvoice</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesInvoiceBulk" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="25">CreateBatchSalesInvoiceBulk</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesInvoiceGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="26">CreateBatchSalesInvoiceGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesInvoiceBulkGetBackTransactionIDs" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="27">CreateBatchSalesInvoiceBulkGetBackTransactionIDs</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesCreditNote" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="28">CreateBatchSalesCreditNote</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesCreditNoteBulk" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="29">CreateBatchSalesCreditNoteBulk</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesCreditNoteGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="30">CreateBatchSalesCreditNoteGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesCreditNoteBulkGetBackTransactionIDs" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="31">CreateBatchSalesCreditNoteBulkGetBackTransactionIDs</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesInvoice" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="32">CreateBatchPurchasesInvoice</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesInvoiceBulk" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="33">CreateBatchPurchasesInvoiceBulk</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesInvoiceGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="34">CreateBatchPurchasesInvoiceGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesInvoiceBulkGetBackTransactionIDs" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="35">CreateBatchPurchasesInvoiceBulkGetBackTransactionIDs</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesDebitNote" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="36">CreateBatchPurchasesDebitNote</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesDebitNoteBulk" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="37">CreateBatchPurchasesDebitNoteBulk</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesDebitNoteGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="38">CreateBatchPurchasesDebitNoteGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesDebitNoteBulkGetBackTransactionIDs" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="39">CreateBatchPurchasesDebitNoteBulkGetBackTransactionIDs</a></li>
                     </ul>
                     <p></p>
                     <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>Validation Added For GL Account Type</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Bugfix </p>
                     <p>Ensure that a GL Account on invoice lines are not of type control on Create Batch Purchases or Create Batch Sales web methods.</p>
                     <p><b>Examples: </b>The error before was generic and non-descriptive. It will now return a message similar to this: Lines with GL account control type cannot be used. The GL control accounts are {example control GL Account}. </p>
                     <p>Affected methods or classes: </p>
                     <ul>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesInvoice" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="40">CreateBatchSalesInvoice</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesInvoiceBulk" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="41">CreateBatchSalesInvoiceBulk</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesInvoiceGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="42">CreateBatchSalesInvoiceGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesInvoiceBulkGetBackTransactionIDs" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="43">CreateBatchSalesInvoiceBulkGetBackTransactionIDs</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesCreditNote" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="44">CreateBatchSalesCreditNote</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesCreditNoteBulk" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="45">CreateBatchSalesCreditNoteBulk</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesCreditNoteGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="46">CreateBatchSalesCreditNoteGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchSalesCreditNoteBulkGetBackTransactionIDs" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="47">CreateBatchSalesCreditNoteBulkGetBackTransactionIDs</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesInvoice" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="48">CreateBatchPurchasesInvoice</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesInvoiceBulk" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="49">CreateBatchPurchasesInvoiceBulk</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesInvoiceGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="50">CreateBatchPurchasesInvoiceGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesInvoiceBulkGetBackTransactionIDs" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="51">CreateBatchPurchasesInvoiceBulkGetBackTransactionIDs</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesDebitNote" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="52">CreateBatchPurchasesDebitNote</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesDebitNoteBulk" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="53">CreateBatchPurchasesDebitNoteBulk</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesDebitNoteGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="54">CreateBatchPurchasesDebitNoteGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/CreateBatchPurchasesDebitNoteBulkGetBackTransactionIDs" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="55">CreateBatchPurchasesDebitNoteBulkGetBackTransactionIDs</a></li>
                     </ul>
                     <p></p>
                     <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>Validation added for Customer/Supplier existence when Posting Journals</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>Ensure that a <a href="https://github.com/accountsIQ/API-Wiki/wiki/WSLedgerJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="56">journal's</a> <a href="https://github.com/accountsIQ/API-Wiki/wiki/Customer" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="57">Customer</a>/<a href="https://github.com/accountsIQ/API-Wiki/wiki/Supplier" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="58">Supplier</a>(Account) exists when trying to post a journal.</p>
                     <p><b>Examples: </b>The error before was generic and non-descriptive. It will now return a message similar to this: Purchases/Sales {example account code} does not exist. The ErrorCode and Status field will not change, only the error message. </p>
                     <p>Affected methods or classes: </p>
                     <ul>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesCreditJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="59">PostPurchasesCreditJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesCreditJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="60">PostPurchasesCreditJournalGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesDebitJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="61">PostPurchasesDebitJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesDebitJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="62">PostPurchasesDebitJournalGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesCreditJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="63">PostSalesCreditJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesCreditJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="64">PostSalesCreditJournalGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesDebitJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="65">PostSalesDebitJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesDebitJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="66">PostSalesDebitJournalGetBackTransactionID</a></li>
                     </ul>
                     <p></p>
                     <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                  </li>
                  <li style="margin:20px 0px 30px 0px">
                     <h3>Validation Added For GL Account Type on Journal when Posting Journals</h3>
                     <p><b>Status: </b>Released <span style="margin-left:20px"></span><b>Type: </b>Enhancement </p>
                     <p>Ensure that a <a href="https://github.com/accountsIQ/API-Wiki/wiki/WSLedgerJournalLine" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="67">journals</a> line GL Account exists when trying to post a journal.</p>
                     <p><b>Examples: </b>The error before was generic and non-descriptive. It will now return a message similar to this: Lines with GL account control type cannot be used. The GL control accounts are {example control GL Account}. The ErrorCode and Status field will not change, only the error message. </p>
                     <p>Affected methods or classes: </p>
                     <ul>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesCreditJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="68">PostPurchasesCreditJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesCreditJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="69">PostPurchasesCreditJournalGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesDebitJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="70">PostPurchasesDebitJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostPurchasesDebitJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="71">PostPurchasesDebitJournalGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesCreditJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="72">PostSalesCreditJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesCreditJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="73">PostSalesCreditJournalGetBackTransactionID</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesDebitJournal" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="74">PostSalesDebitJournal</a></li>
                        <li><a href="https://github.com/accountsIQ/API-Wiki/wiki/PostSalesDebitJournalGetBackTransactionID" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="75">PostSalesDebitJournalGetBackTransactionID</a></li>
                     </ul>
                     <p></p>
                     <div style="height:10px; margin:0 auto" aria-hidden="true">&nbsp;</div>
                  </li>
               </ul>
               <p style="margin-bottom:30px">For any questions, feedback or if you wish to unsubscribe from this mailing list, please email us at <a href="mailto:integration@accountsiq.com" target="_blank" rel="noopener noreferrer" data-auth="NotApplicable" data-safelink="true" data-linkindex="76">integration@accountsiq.com</a> </p>
            </div>
         </td>
      </tr>
      <tr>
         <td style="padding: 15px; text-align: center; font-size: 12px; background-color: rgb(64, 64, 64) !important; color: rgb(204, 204, 204) !important;">
            <p style="margin: 0px; font-size: 14px; line-height: 20px; color: rgb(204, 204, 204) !important;">® 2022 AccountsIQ, Integration Team <br aria-hidden="true"></p>
         </td>
      </tr>
   </tbody>
</table>