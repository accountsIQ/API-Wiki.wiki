The `UpdateDepartment` modifies the description and active status of a Department (or BI Code).

Use this when you wish to retire a code or simply update the description. Note that the code itself is immutable.

## Declaration

### `C#`

```c#
public WSResultStatus UpdateDepartment(String token, String departmentID, String newDescription, Boolean active)
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>departmentID</td><td>String</td><td>The unique and immutable code for this BI Code / Department. This must already exist in the system.</td></tr>
<tr><td>newDescription</td><td>String</td><td>The new description of the BI Code / Department. This appears on listings and reports.</td></tr>
<tr><td>active</td><td>Boolean</td><td>The active status flag: `true` for active, `false` for inactive.</td></tr>
</table>


## Example
The following example creates an invoice, a receipt and perform an allocation:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
	var result = ws.UpdateDepartment(auth, "DEPT1", "New description", true);
        if(!result.Result) throw new Exception("Could not update the department");
}
``` 

## See Also

* [[UpdateDepartmentDimensionSetup]]
* [[GetDepartmentList]]
* [[CreateDepartment]]