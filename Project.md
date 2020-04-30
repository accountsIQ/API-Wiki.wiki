A `Project` is the main unit of work in the Project Ledger. It is linked to a Customer and BI Code on AccountsIQ. Timesheets, Activities, Expenses and Outlays are added against a Project too. Depending on its billing type, you can create invoices and have them transfered to AccountsIQ as Sales Invoices. Last but not least, the whole WIP (Work in Progress) listing works off Projects information on the system.

## Project members
<table>
<tr><th>Name </th><th>Type</th><th>Mandatory</th><th>Description</th><th>Constraints</th></tr>
<tr>
<td>ProjectCode</td>
<td>String</td>
<td>Yes</td>
<td>This is the unique identifier of a project within the system</td>
<td><ul>
<li>Must be unique</li>
<li>Project Code cannot exceed 50 characters</li>
</ul></td>
</tr>

<tr>
<td>Name</td>
<td>String</td>
<td>Yes</td>
<td>Name of the project within the system.</td>
<td><ul>
<li>Project Code cannot exceed 200 characters</li>
</ul></td>
</tr>

<tr>
<td>Description</td>
<td>String</td>
<td>Yes</td>
<td>Description of the project within the system.</td>
<td><ul>
<li>Project Code cannot exceed 1000 characters</li>
</ul></td>
</tr>

<tr>
<td>BillingType</td>
<td>String</td>
<td>Yes</td>
<td>The way the project will be treated when it comes to billing time. <bold>Milestone</bold>: Create targets for a fixed fee, reach them and bill them in a certain date. `Time & Materials`: Billed purely on the Timesheets entered against it. `Retainer`: Bill a certain amount in with an specific frequency, such as weekly, monthly, yearly, etc.</td>
<td><ul>
<li>Must be of the values from the enumeration `ProjectBillingType`: `Milestone`, `TimeAndMaterials` or `Retainer`</li>
</ul></td>
</tr>

<tr>
<td>PricingType</td>
<td>String</td>
<td>Yes</td>
<td>This is relevant `to the way the Timesheets `value` is calculated as you'll decide where the Rate is coming from when calculating the `Value = Rate * Hours entered`. It could come from the Activity selected on the timesheet or the Employee who entered the Timesheet. Each of these elements of the system allows you to enter a default rate value.</td>
<td><ul>
<li>Must be of the values from the enumeration `ProjectPricingType`: `ActivityRate` or `EmployeeRate`</li>
</ul></td>
</tr>

<tr>
<td>Status</td>
<td>String</td>
<td>Yes</td>
<td>This is an informative field to know in what stage the project currently is. The only relevant Status that will have an impact on the system is if it's `Closed` as you won't be able to bill or enter timesheets against it.</td>
<td><ul>
<li>Must be of the values from the enumeration `ProjectStatus`: `Quote`, `Confirmed`, `Live`, `Complete` or `Closed`</li>
</ul></td>
</tr>

</table>
