The `GetStockItemList` function retrieves a list of all inactive [[StockItem]] from an entity. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfStockItem GetInactiveStockItemList(string token)
```
 
### `Visual Basic`

```vb
Public Function GetInactiveStockItemList(ByVal token As String) As WSResult2OfArrayOfStockItem
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  WSResult2OfArrayOfStockItem r = ws.GetInactiveStockItemList(auth);
  Assert.IsTrue(r.Result != null);
  // Do something with each item
}
``` 
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not auth Is Nothing) Then
  Dim r As WSResult2OfArrayOfStockItem = ws.GetInactiveStockItemList(auth)
  Assert.IsTrue((Not r.Result Is Nothing))
  ' Do something with each item
End If
```

## See Also

* [[StockItem]]
* [[WSResultStatus]]