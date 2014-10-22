The `GetActiveCustomerList` function retrieves a list of arrays containing the code and name of active customers from an entity. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfCustomer GetActiveCustomerList(string token)
```

### `Visual Basic`

```vb
Public Function GetActiveCustomerList(ByVal token As String) As WSResult2OfArrayOfCustomer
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
  // Get the list of active customers
  accountsIQ.WSResult2OfArrayOfCustomer cuslist = ws.GetActiveCustomerList(auth);
  Assert.IsNotNull(cuslist.Result);

  if (cuslist.Status == OperationStatus.Success)
  {
    foreach (Customer c in cuslist.Result)
    {
      // Do something with each customer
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
  ' Get the list of active customers
  Dim cuslist As WSResult2OfArrayOfCustomer = ws.GetActiveCustomerList(auth)
  Assert.IsNotNull(cuslist.Result)
  If (cuslist.Status = OperationStatus.Success) Then
    Dim c As Customer
    For Each c In cuslist.Result
      ' Do something with each customer
    Next
  End If
  Else Then
    'Use the ErrorCode field to pinpoint the problem
  End If
End If
```
##See Also

* [[WSResultStatus]]