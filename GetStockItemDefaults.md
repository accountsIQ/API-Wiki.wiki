The `GetStockItemDefaults` function retrieves all default values used when creating new `StockItems`. 

## Declaration

### `C#`

```c#
public WSResult2OfStockItemDefaults GetStockItemDefaults(string token)
```
### `Visual Basic`

```vb
Public Function GetStockItemDefaults(ByVal token As String) As WSResult2OfStockItemDefaults
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

## Example

The following example loads a the current `StockItem` defaults.

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  WSResult2OfStockItemDefaults defaults = this.ws.GetStockItemDefaults(this.auth);
  if( defaults.Status == OperationStatus.SUCCESS )
  {
    String taxID = defaults.TaxID;
  }
}
```
### `Visual Basic`

```vb
Dim ws As New Integration_1_1

Dim auth As String = ws.Login(entityID, partnerKey, userKey)      
If (Not Me.auth Is Nothing) Then
  Dim defaults As WSResult2OfStockItemDefaults = Me.ws.GetStockItemDefaults(Me.auth)
  If (defaults.Status = OperationStatus.Success) Then
      Dim taxID As String
      taxID = defaults.TaxID
  End If
End If
```
## See Also

* [[StockItemDefaults]]
* [[WSResultStatus]]