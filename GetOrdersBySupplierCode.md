The `GetOrdersBySupplierCode` function retrieves a list of Orders that have been created for a given Supplier. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfOrder GetOrdersBySupplierCode(string token, string SupplierCode)
```
 
### `Visual Basic`

```vb
Public Function GetOrdersBySupplierCode(ByVal token As String, ByVal SupplierCode As String) As WSResult2OfArrayOfOrder 
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>SupplierCode</td><td>String</td><td>Code of the Supplier to retrieve the orders of.</td>
</table> 

## Example
### `C#`

```c# 
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
    WSResult2OfArrayOfOrder order = ws.GetOrdersBySupplierCode(auth, "TESTINTEGR");
    // Use the orders
}
``` 
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not auth Is Nothing) Then
    Dim orders As WSResult2OfArrayOfOrder = ws.GetOrdersBySupplierCode(Me.auth, "TESTINTEGR")
    If ((orders.Status = OperationStatus.Success) AndAlso (Not orders.Result Is Nothing)) Then
        Dim order As Order 
        For Each order In orders.Result
          ' Use the order
        Next
    End If
End If
```

## See Also

* [[Order]]
* [[WSResultStatus]]