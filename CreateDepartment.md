The `CreateDepartment` is used to create a new BI Code (or Department) in the system. You can amend it later on with [[UpdateDepartment]].

## Declaration

### `C#`

```c#
public WSResultStatus CreateDepartment(String token, String id, String description, String analysisCode1, String analysisCode2, String analysisCode3, String analysisCode4, String analysisCode5, String analysisCode6)
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>departmentID</td><td>String</td><td>The unique and immutable code for this BI Code / Department. This must not already exist in the system.</td></tr>
<tr><td>description</td><td>String</td><td>The description of the BI Code / Department. This appears on listings and reports.</td></tr>
<tr><td>analysisCode1</td><td>String</td><td>Optionally link this BI Code to a BI Element of the first BI Dimension. This is used to classify the same data movement in up to 6 different BI Dimensions.</td></tr>
<tr><td>analysisCode2</td><td>String</td><td>Optionally link this BI Code to a BI Element of the second BI Dimension. This is used to classify the same data movement in up to 6 different BI Dimensions.</td></tr>
<tr><td>analysisCode3</td><td>String</td><td>Optionally link this BI Code to a BI Element of the third BI Dimension. This is used to classify the same data movement in up to 6 different BI Dimensions.</td></tr>
<tr><td>analysisCode4</td><td>String</td><td>Optionally link this BI Code to a BI Element of the fourth BI Dimension. This is used to classify the same data movement in up to 6 different BI Dimensions.</td></tr>
<tr><td>analysisCode5</td><td>String</td><td>Optionally link this BI Code to a BI Element of the fifth BI Dimension. This is used to classify the same data movement in up to 6 different BI Dimensions.</td></tr>
<tr><td>analysisCode6</td><td>String</td><td>Optionally link this BI Code to a BI Element of the sixth BI Dimension. This is used to classify the same data movement in up to 6 different BI Dimensions.</td></tr>
</table>

You do not need to send any analysis code ID (BI Dimension Element code), or you can send one or multiple of them. You can send for instance the third and fourth dimension code without sending the first or second.

## Example
The following example creates an invoice, a receipt and perform an allocation:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
	var result = ws.CreateDepartment(auth, "IE-PL1", null, null, "Ireland", "Product Line 1", null, null);
    if(result.Status != OperationStatus.Created) throw new Exception("");

    var department = ws.GetDepartmentList(auth).Result.First(d => d.DepartmentID == "IE-PL1");
}
``` 

## See Also

* [[GetDepartmentList]]
* [[UpdateDepartment]]
* [[UpdateDepartmentDimensionSetup]]