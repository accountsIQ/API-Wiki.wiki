The `AddAnalysisCode` function saves a modified invoice back to the system. 

## Declaration

### `C#`

```c#
public WSResultStatus AddAnalysisCode(String token, String groupID, WSAnalysisDimensionCode analysisCode, Boolean create)
```
### `Visual Basic`

```vb
Public Function AddAnalysisCode(String token, String groupID, WSAnalysisDimensionCode analysisCode, Boolean create) As WSResultStatus

```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>groupID</td><td>String</td><td>The analysis group where to add the new analysis code (values: A1, A2, A3, A4, A5, A6)</td>
<tr><td>analysisCode</td><td>[[WSAnalysisDimensionCode]]</td><td>The new analysis code to be added.</td>
<tr><td>create</td><td>Boolean</td><td>Flag indicating whether to create the analysis code if it does not already exist. If the analysis code already exist the flag is ignored. If the analysis code does not already exist and the flag is on, it is is created. If it does not already exist and the flag is off, the analysis code is not created. If the analysis code does not already exist and the flag is off, the analysis code is not created.</td>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  var newAnalysisCode = new WSAnalysisDimensionCode();
  newAnalysisCode.Code = "Code1";
  newAnalysisCode.Description= "Code 1 Description";

  WSResultStatus r = ws.AddAnalysisCode(auth, newAnalysisCode, true);
  Assert.IsTrue(r.Status == OperationStatus.Success);
}
```

## See Also

* [[WSAnalysisDimensionCode]]
* [[GetAnalysisDimensionSetup]]
* [[GetDepartmentsByAnalysisCode]]
* [[UpdateDepartmentDimensionSetup]]