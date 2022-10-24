Departments or Tracking Codes are used to tag transactions entered in the system. Each tracking code is linked to several analysis groups. These groups can then be used to report and analyse the data. 

## Department

`Department members`
<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>DepartmentID</td><td>String</td><td>Get the identifier of a department.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the description of a Department.</td><td><ul><li>Cannot be null.</li><li>Cannot be longer than 500 characters long.</li></ul></td></tr>
<tr><td>AnalysisCode1</td><td>String</td><td>Get or Set the value of the first analysis group linked to the Department.</td><td><ul></ul></td></tr>
<tr><td>AnalysisCode2</td><td>String</td><td>Get or Set the value of the second analysis group linked to the Department.</td><td><ul></ul></td></tr>
<tr><td>AnalysisCode3</td><td>String</td><td>Get or Set the value of the third analysis group linked to the Department.</td><td><ul></ul></td></tr> 
<tr><td>AnalysisCode4</td><td>String</td><td>Get or Set the value of the fourth analysis group linked to the Department.</td><td><ul></ul></td></tr>  
<tr><td>AnalysisCode5</td><td>String</td><td>Get or Set the value of the fifth analysis group linked to the Department.</td><td><ul></ul></td></tr>    
<tr><td>AnalysisCode6</td><td>String</td><td>Get or Set the value of the sixth analysis group linked to the Department.</td><td><ul></ul></td></tr>  
<tr><td>IsActive</td><td>Boolean</td><td>Get or Set a flag indicating whether the department is active or not. Inactive departments do not appear in transaction coding screen lookups.</td><td><ul></ul></td></tr>
</table>