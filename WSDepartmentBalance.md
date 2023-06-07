This structure represents a trial balance line detail.

## WSDepartmentBalance

`WSDepartmentBalance`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>DepartmentID</td><td>String</td><td>The code of the department pertaining to the line balance. At least one of those lines will have an empty `DepartmentID` regrouping the balances of the transaction not linked to any departments.</td></tr>

<tr><td>BudgetBalance</td><td>Decimal</td><td>The overall balance to date of the GL account on the given department ID. If the GL Account is either a Profit or Revenue account, the balance is reset at the start of each financial year.</td></tr>
<tr><td>PeriodMovement</td><td>Decimal</td><td>The movement recorded against the GL account code and department within the given period.</td></tr>

<tr><td>BudgetBalance</td><td>Decimal</td><td>The overall budget balance to date of the GL account on the given department ID. If the GL Account is either a Profit or Revenue account, the balance is reset at the start of each financial year.</td></tr>
<tr><td>BudgetPeriodMovement</td><td>Decimal</td><td>The budget movement recorded against the GL account code and department within the given period.</td></tr>


<tr><td>RevisedBudgetBalance</td><td>Decimal</td><td>The overall revised budget balance to date of the GL account on the given department ID. If the GL Account is either a Profit or Revenue account, the balance is reset at the start of each financial year.</td></tr>
<tr><td>RevisedBudgetPeriodMovement</td><td>Decimal</td><td>The revised budget movement recorded against the GL account code and department within the given period.</td></tr>

<tr><td>AnalaysisCode1</td><td>String</td><td>Each department can optionally be linked to up to 6 analysis groups. This represent the link to the first analysis group.</td></tr>
<tr><td>AnalaysisCode2</td><td>String</td><td>Each department can optionally be linked to up to 6 analysis groups. This represent the link to the second analysis group.</td></tr>
<tr><td>AnalaysisCode3</td><td>String</td><td>Each department can optionally be linked to up to 6 analysis groups. This represent the link to the third analysis group.</td></tr>
<tr><td>AnalaysisCode4</td><td>String</td><td>Each department can optionally be linked to up to 6 analysis groups. This represent the link to the fourth analysis group.</td></tr>
<tr><td>AnalaysisCode5</td><td>String</td><td>Each department can optionally be linked to up to 6 analysis groups. This represent the link to the fifth analysis group.</td></tr>
<tr><td>AnalaysisCode6</td><td>String</td><td>Each department can optionally be linked to up to 6 analysis groups. This represent the link to the sixth analysis group.</td></tr>
</table>