This structure represents a budget.

## WSBudgetHeader

`WSBudgetHeader`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>Year</td><td>Int32</td><td>The financial year for which the trial balance was run.</td></tr>
<tr><td>DataType</td><td>enum [[BudgetDataType]]</td><td>The type of budget you wish to save. 'Budget' or 'RevisedBudget'</td></tr>
<tr><td>Entries</td><td>List< [[BudgetEntry]] ></td><td>Gl Account budget data</td></tr>
<tr><td>ValidationErrors</td><td>List<[[DataErrorDTO]]></td><td>Gl Account budget data</td></tr>
</table>
