The `GetDepartmentById` function retrieves a specific Department based on the provided Id. 

`Note`: 
The Departments can be renamed in the system and may be called Tracking Codes, Projects or anything else. This method is still the only one to call and does not change name. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfCustomer GetCustomersBy(string token, WSGetCustomersByQuery query)
```

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>departmentId</td><td>String</td><td>The department ID to be retrieved.</td>
</table>

## See Also

* [[Department]]
* [[WSResultStatus]]
* [[GetDepartmentsByAnalysisCode]]
* [[GetDepartmentList]]