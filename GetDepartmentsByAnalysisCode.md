The `GetDepartmentList` function retrieves the list of all available departments (whether active or inactive). 

`Note`: 
The Departments can be renamed in the system and may be called Tracking Codes, Projects or anything else. This method is still the only one to call and does not change name. 

## Declaration

### `C#`

```c#
public WSResult2<Department[]> GetDepartmentsByAnalysisCode(String token, WSGetDepartmentByAnalysisCodeQuery query)
```

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

## See Also

* [[WSGetDepartmentByAnalysisCodeQuery]]
* [[Department]]
* [[WSResultStatus]]
* [[GetDepartmentById]]
* [[GetDepartmentList]]