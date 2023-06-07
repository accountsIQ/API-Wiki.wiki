This structure represents a trial balance line.

## WSBalance

`WSBalance`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>GLAccountCode</td><td>String</td><td>The code of the GL account whose balanced is being analysed.</td></tr>
<tr><td>GLAccountName</td><td>String</td><td>The name of the GL account whose balanced is being analysed.</td></tr>
<tr><td>OverallPeriodMovement</td><td>Decimal</td><td>Summary of all movements on the account within the given period.</td></tr>
<tr><td>OverallBalance</td><td>Decimal</td><td>Overall balance over time of the GL account. If the account is either a Profit or Revenue account, they reset to 0 at the start of each financial year.</td></tr>

<tr><td>OverallBudgetPeriodMovement</td><td>Decimal</td><td>Summary of all budget movements on the account within the given period.</td></tr>
<tr><td>OverallBudgetBalance </td><td>Decimal</td><td>Overall budget balance over time of the GL account.</td></tr>

<tr><td>OverallRevisedBudgetPeriodMovement</td><td>Decimal</td><td>Summary of all revised budget movements on the account within the given period.</td></tr>
<tr><td>OverallRevisedBudgetBalance </td><td>Decimal</td><td>Overall revised budget balance over time of the GL account.</td></tr>

<tr><td>DepartmentBalances</td><td>[[[WSDepartmentBalance]]]</td><td>The detail of the balance of the GL account code,
 split by department ID.</td></tr>
</table>