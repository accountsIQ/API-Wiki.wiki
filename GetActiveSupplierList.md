The `GetActiveSupplierList` function retrieves a list of arrays containing the code and name of active Suppliers from an entity. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfSupplier GetActiveSupplierList(string token)
```

### `Visual Basic`

```vb 
Public Function GetActiveSupplierList(ByVal token As String) As WSResult2OfArrayOfSupplier
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

## Example

### `C#`

```c#
Integration_1_1 ws = new Integration_1_1();
String auth = ws.Login(entityID, partnerKey, userKey);

if (auth != null)
{
  // Get the list of active Suppliers
  accountsIQ.WSResult2OfArrayOfSupplier suplist = ws.GetActiveSupplierList(auth);
  Assert.IsNotNull(suplist.Result);

  if (suplist.Status == OperationStatus.Success)
  {
    foreach (Supplier c in suplist.Result)
    {
      // Do something with each Supplier
    }
  }
  else
  {
    // Use the ErrorCode field to pinpoint the problem
  }
}
```
### `Visual Basic`

```vb
Dim ws As New Integration_1_1

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not auth Is Nothing) Then
  ' Get the list of active Suppliers
  Dim suplist As WSResult2OfArrayOfSupplier = ws.GetActiveSupplierList(auth)
  Assert.IsNotNull(suplist.Result)
  If (suplist.Status = OperationStatus.Success) Then
    Dim c As Supplier
    For Each c In suplist.Result
      ' Do something with each Supplier
    Next
  End If
  Else Then
    'Use the ErrorCode field to pinpoint the problem
  End If
End If
```
##See Also

* [[WSResultStatus]]
 