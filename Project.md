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
<li>Project Code is Inactive (only when calling UpdateProject)</li>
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
<td>ProjectBillingType</td>
<td>Yes</td>
<td>The way the project will be treated when it comes to billing time. <strong>Milestone</strong>: Create targets for a fixed fee, reach them and bill them in a certain date. <strong>Time & Materialse</strong>: Billed purely on the Timesheets entered against it. <strong>Retainere</strong>: Bill a certain amount in with an specific frequency, such as weekly, monthly, yearly, etc.</td>
<td><ul>
<li>Must be of the values from the enumeration <strong>ProjectBillingType: Milestonee, TimeAndMaterials or Retainere</strong></li>
<li>The BillingType field cannot be modified by calling UpdateProject, so it can only be set once when creating a new project thrugh CreateProject</li>
</ul></td>
</tr>

<tr>
<td>PricingType</td>
<td>ProjectPricingType</td>
<td>Yes</td>
<td>This is relevant to the way the Timesheets Value is calculated as you'll decide where the Rate is coming from when calculating the <strong>Value = Rate * Hours entered</strong>. It could come from the Activity selected on the timesheet or the Employee who entered the Timesheet. Each of these elements of the system allows you to enter a default rate value.</td>
<td><ul>
<li>Must be of the values from the enumeration <strong>ProjectPricingType: ActivityRate or EmployeeRate</strong></li>
<li>The PricingType field cannot be modified by calling UpdateProject, so it can only be set once when creating a new project thrugh CreateProject</li>
</ul></td>
</tr>

<tr>
<td>Status</td>
<td>ProjectStatus</td>
<td>Yes</td>
<td>This is an informative field to know in what stage the project currently is. The only relevant Status that will have an impact on the system is if it's <strong>Closed</strong> as you won't be able to bill or enter timesheets against it.</td>
<td><ul>
<li>Must be of the values from the enumeration <strong>ProjectStatus: Quote, Confirmed, Live, Complete or Closed</strong></li>
</ul></td>
</tr>

<tr>
<td>AIQCustomerCode</td>
<td>String</td>
<td>Yes</td>
<td>This is the Customer Code linked to this Project which then will be used when billing the project on the Project Ledger and translating into a Customer Sales Invoice on AccountsIQ, as the Invoice needs a valid Customer associated to it on the header.</td>
<td><ul>
<li>Customer Code cannot exceed 50 characters</li>
<li>Customer Code must exist</li>
<li>Customer Code must be active</li>
</ul></td>
</tr>

<tr>
<td>AIQBICodeID</td>
<td>String</td>
<td>Yes</td>
<td>This is the BI Code/Department linked to this Project which then will be used when billing the project on the Project Ledger and translating into a Customer Sales Invoice on AccountsIQ, as the Invoice needs a valid BI Code/Department associated to each invoice line (Note: this doesn't go on the header, but on each of the lines)</td>
<td><ul>
<li>BI Code/Department cannot exceed 50 characters</li>
<li>BI Code/Department must exist</li>
<li>BI Code/Department must be active</li>
</ul></td>
</tr>

<tr>
<td>ProjectManagerEmployeeNumber</td>
<td>String</td>
<td>No</td>
<td>This is the Employee Number which has been granted with Project Manager priviliges within the Project Ledger.</td>
<td><ul>
<li>ProjectManagerEmployeeNumber cannot exceed 50 characters</li>
<li>ProjectManagerEmployeeNumber must exist</li>
<li>ProjectManagerEmployeeNumber is invalid. The Employee does not have Project Manager priviliges</li>
</ul></td>
</tr>

<tr>
<td>StatusNote</td>
<td>String</td>
<td>No</td>
<td>Some note of the overall Status of the project.</td>
<td><ul>
<li>If set, StatusNotecannot exceed 250 characters</li>
</ul></td>
</tr>

<tr>
<td>CategoryNote</td>
<td>String</td>
<td>No</td>
<td>Some note about the Category of the project.</td>
<td><ul>
<li>If set, CategoryNoteexceed 250 characters</li>
</ul></td>
</tr>

<tr>
<td>CalendarRBGColour</td>
<td>RBGCalendarColour</td>
<td>No</td>
<td>The colour to be used when drawing specific forms on the Scheduler module of the Project Ledger.</td>
<td><ul>
<li>If specified, must be of the values from the enumeration <strong>RBGCalendarColour</strong>, otherwise <strong>RGB_FFFFFF (white colour)</strong> will be assigned by default.</li>
</ul></td>
</tr>

</table>

## See Also

* [[CreateProject]]
* [[UpdateProject]]