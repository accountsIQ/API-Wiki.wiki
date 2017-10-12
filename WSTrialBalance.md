This structure represents a trial balance.

## WSTrialBalance

`WSTrialBalancemembers`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>FinancialYear</td><td>Int32</td><td>The financial year for which the trial balance was run.</td></tr>
<tr><td>PeriodName</td><td>String</td><td>The name of the period within a given financial year, for which the trial balance was run.</td></tr>
<tr><td>PeriodNumber</td><td>Int32</td><td>The number of the period within a given financial year, for which the trial balance was run.</td></tr>
<tr><td>Balances</td><td>[ [[WSBalance]] ]</td><td>Detail of the trial balance split by GL Account Code.</td></tr>
</table>