The `GetDepartmentsByAnalysisCode` function retrieves the list of all available departments (whether active or inactive) by searching one or more dimension values in each of the A1-A6 dimensions.

`Note`: 
The Departments can be renamed in the system and may be called Tracking Codes, Projects or anything else. This method is still the only one to call and does not change name. 

## Declaration

### `C#`

```c#
public WSResult2<Department[]> GetDepartmentsByAnalysisCode(String token, WSGetDepartmentByAnalysisCodeQuery query)
```

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>query</td><td>WSGetDepartmentByAnalysisCodeQuery</td><td>The object containing the list of A1-A6 dimensions by which to filter</td></tr>
</table>

The query itself follows this structure `WSGetDepartmentByAnalysisCodeQuery` with the following members:

<table>
<tr><th>Name</th><th>Type</th><th>Description</th><th>Mandatory</th></tr>
<tr><td>a1Filter</td><td>String array</td><td>List of dimension values to search on the A1 dimension.</td><td>No</td></tr>
<tr><td>a2Filter</td><td>String array</td><td>List of dimension values to search on the A2 dimension.</td><td>No</td></tr>
<tr><td>a3Filter</td><td>String array</td><td>List of dimension values to search on the A3 dimension.</td><td>No</td></tr>
<tr><td>a4Filter</td><td>String array</td><td>List of dimension values to search on the A4 dimension.</td><td>No</td></tr>
<tr><td>a5Filter</td><td>String array</td><td>List of dimension values to search on the A5 dimension.</td><td>No</td></tr>
<tr><td>a6Filter</td><td>String array</td><td>List of dimension values to search on the A6 dimension.</td><td>No</td></tr>
</table>

## See Also
* [[Department]]
* [[WSResultStatus]]
* [[GetDepartmentById]]
* [[GetDepartmentList]]