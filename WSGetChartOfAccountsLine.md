The `WSGetChartOfAccountsLine` is a structure used when getting the Chart of Accounts. Contains information of the accounts in the general ledger.


## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>Code</td>   				<td>String</td>   	<td>The code of the account. </td>
<tr><td>Description</td>   			<td>String</td>   	<td>Description of the account. </td>
<tr><td>AccountType</td>   			<td>String</td>   	<td>The type of the account. </td>
<tr><td>DefaultTaxID</td>   			<td>String</td>   	<td>The default tax Id assigned to this account. </td>
<tr><td>GLCategoryID</td>   			<td>String</td>   	<td>The Id of the GL Category assigned to this account. </td>
<tr><td>GLSubCategoryID</td>    		<td>String</td>   	<td>The Id of the GL Sub Category assigned to this account. </td>
<tr><td>GLCategory</td>   			<td>String</td>   	<td>The name of the GL Category assigned to this account. </td>
<tr><td>GLSubCategory</td>   			<td>String</td>   	<td>The name of the GL Sub Category assigned to this account. </td>
<tr><td>DepartmentID (BI Code)</td>   		<td>String</td>   	<td>BI Code assigned to the account (ID of the department). </td>
<tr><td>IsDepartmental (Requires BI Code)</td>  <td>Boolean</td>   	<td>States if all transactions associated with this account require a BI Code (department) </td>
<tr><td>BalanceSheetType</td>   		<td>String</td>   	<td>The type of the balance sheet for the account. </td>
<tr><td>GLCategoryTypeID</td>   		<td>String</td>   	<td>The Id of the GL Category Type assigned to this account. </td>
<tr><td>GLCategoryTypeDescription</td>   	<td>String</td>   	<td>The description of the GL Category Type assigned to this account. </td>
<tr><td>IsActive</td>   			<td>Boolean</td>  	<td>States whether account is active or not. </td>
<tr><td>CurrencyCode</td>   			<td>String</td>   	<td>The currency code assigned to this account. </td>
<tr><td>GLGroupID</td>   			<td>String</td>   	<td>The Id of the Group Id assigned to the account. </td>
<tr><td>GLGroup</td>   				<td>String</td>   	<td>The name of the Group Id assigned to the account. </td>
</table>


## See Also

* [[GetChartOfAccounts]]