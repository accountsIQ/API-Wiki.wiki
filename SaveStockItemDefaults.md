The `SaveStockItemDefaults` function validates and modifies the `StockItem` defaults. 

## Declaration

### `C#`

```c# 
public WSResultStatus SaveStockItemDefaults(string token, StockItemDefaults StockItemDefaults)
```
### `Visual Basic`

```vb 
Public Function SaveStockItemDefaults(ByVal token As String, ByVak StockItemDefaults AS StockItemDefaults) As WSResultStatus
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>StockItemDefaults</td><td>StockItemDefaults</td><td>The modified StockItem defaults to save.</td>
</table> 

## Example

The following example loads and then modifies the current `StockItem` defaults:
### `C#`

```c# 
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  WSResult2OfStockItemDefaults defaults = this.ws.GetStockItemDefaults(this.auth);
  if( defaults.Status == OperationStatus.SUCCESS )
  {
    defaults.TaxID = "V01";
    WSResultStatus result = this.ws.SaveStockItemDefaults(this.auth, defaults);
    if( result.Status == OperationStatus.SUCCESS )
    {
      // SUCCESS
    }
    else
    {
      // FAILURE
    }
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
      defaults.TaxID = "V01"
      Dim result AS WSResultStatus = Me.ws.SaveStockItemDefaults(Me.auth, defaults)
      If ( result.Status = OperationStatus.Success ) Then
        ' SUCCESS
      Else
        ' FAILURE
      End If
  End If
End If
```
## See Also

* [[StockItemDefaults]]
* [[WSResultStatus]]