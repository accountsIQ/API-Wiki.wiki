The `SaveCustomerDefaults` function validates and modifies the Customer defaults. 

## Declaration
### `C#`

```c#
public WSResultStatus SaveCustomerDefaults(string token, AccountDefaults customerDefaults)
```
 
### `Visual Basic`

```vb
Public Function SaveCustomerDefaults(ByVal token As String, ByVak customerDefaults AS AccountDefaults) As WSResultStatus
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>customerDefaults</td><td>AccountDefaults</td><td>The modified Customer defaults to save.</td>
</table>

## Example
The following example loads and then modifies the current Customer defaults:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  WSResult2OfAccountDefaults defaults = this.ws.GetCustomerDefaults(this.auth);
  if( defaults.Status == OperationStatus.SUCCESS )
  {
    defaults.TaxID = "V01";
    WSResultStatus result = this.ws.SaveCustomerDefaults(this.auth, defaults);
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
  Dim defaults As WSResult2OfAccountDefaults = Me.ws.GetCustomerDefaults(Me.auth)
  If (defaults.Status = OperationStatus.Success) Then
      defaults.TaxID = "V01"
      Dim result AS WSResultStatus = Me.ws.SaveCustomerDefaults(Me.auth, defaults)
      If ( result.Status = OperationStatus.Success ) Then
        ' SUCCESS
      Else
        ' FAILURE
      End If
  End If
End If
```
## See Also

* [[AccountDefaults]]
* [[WSResultStatus]]