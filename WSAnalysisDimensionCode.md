Departments/BI Codes/Tracking Codes are used to tag transactions entered in the system. 
Each of them is linked to one of the six Analysis Groups.
One group can hold multiple Analysis/Dimension codes.
These can then be used to report and analyse the data. 

## WSAnalysisDimensionCode

`WSAnalysisDimensionCode members`
<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>Code</td><td>String</td><td>Get the identifier of a department.</td><td><ul><li>The element code cannot be NULL, empty or more than 50 characters long.</li><li>The code already exists either in this group or in an other group. Please select a unique code.</li></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the description of a Department.</td><td><ul><li>The dimension description cannot be NULL or more than 50 characters long.</li><li>
</table>