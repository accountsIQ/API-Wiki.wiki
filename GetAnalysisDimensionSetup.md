The `GetAnalysisDimensionSetup` function returns the analysis set up of the tracking labels assigned to transactions (the labels are called `DepartmentID` in the API for historical reasons).

Each label can be linked up to six different values under six different analysis dimensions.

## Declaration

### `C#`

```c#
public WSResult2OfWSAnalysisDimension GetAnalysisDimensionSetup(string token)
```
 
### `Visual Basic`

```vb
Public Function GetAnalysisDimensionSetup(ByVal token As String) As WSResult2OfWSAnalysisDimension
```

## Parameter List

Here is the parameter list required to use the function:

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

The returned structure of type `WSAnalysisDimension` has the following members:

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>Code</td><td>String</td><td>The short-hand code of the dimension. For example, a `Country` location, could have an short-hand code of `CTRY`.</td></tr>
<tr><td>Description</td><td>String</td><td>The description of the dimension. For example: `Country`.</td></tr>
<tr><td>DimensionCodes</td><td>WSAnalysisDimensionCode[]</td><td>Detail of the trial balance split by GL Account Code.</td></tr>
</table>

The `WSAnalysisDimensionCode` structure has the following members:

<table>
<tr><th>Name </th><th>Type</th><th>Description</th></tr>
<tr><td>Code</td><td>String</td><td>The short-hand code of the dimension code. For example, under a `Country` location, could have an short-hand code of `IRE` for Ireland.</td></tr>
<tr><td>Code</td><td>String</td><td>The description code of the dimension code. For example, under a `Country` location, could have an entry with a description of `Ireland` (and a short-hand code of `IRE`).</td></tr>
</table>

 
# Examples

### `C#`

```c# 
// Integration is the reference to the accountsIQ web service
Integration ws = new Integration();

// Try to login using the entity ID, the integrator partner key and the user provided key
string auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  WSResult2OfWSAnalysisDimension result = ws.GetAnalysisDimensionSetup(auth);
  if (result.Status == OperationStatus.Success)
  {
      // The operation succeeded
      Console.WriteLine(String.Format("Dimension [{0}] {1}", result.Result.Code, result.Result.Description));
      foreach(var entry in result.Result.DimensionCodes)
      {
          Console.WriteLine(String.Format("\t - [{0}] {1}", entry.Code, entry.Description));
      }
  }
  else if (result.HasExpired)
  {
      // The login has expired. Log the user in again.
  }
  else if (result.Status == OperationStatus.Failure)
  {
      // The operation failed.
      // The ErrorCode field will provide more information as to what is the cause of the failure.
  }
}
else
{
  // The login failed. For security reasons, we cannot give more information on what went wrong.
  // The most likely cause is an incorrect user key or an expired partner key.

  // Put here your error handling for invalid login. Either one of the three piece of information can be incorrect.
}
``` 
