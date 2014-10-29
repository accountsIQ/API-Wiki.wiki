The `GetBankDefaults` function retrieves all default values used when creating new banks. 

## Declaration

### `C#`

```c#
public WSResult2OfBankDefaults GetBankDefaults(string token)
```
### `Visual Basic`

```vb
Public Function GetBankDefaults(ByVal token As String) As WSResult2OfBankDefaults
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

## Example

The following example loads a the current bank defaults.
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  WSResult2OfBankDefaults defaults = this.ws.GetBankDefaults(this.auth);
  if( defaults.Status == OperationStatus.SUCCESS )
  {
    String code = defaults.CurrencyCode;
    String glCat = defaults.GLCategoryID;
    String glSubCat = defaults.GLSubCategoryID;
    String taxID = defaults.TaxID;
  }
}
``` 
### `Visual Basic`

```vb
Dim ws As New Integration_1_1

Dim auth As String = ws.Login(entityID, partnerKey, userKey)      
If (Not Me.auth Is Nothing) Then
  Dim defaults As WSResult2OfBankDefaults = Me.ws.GetBankDefaults(Me.auth)
  If (defaults.Status = OperationStatus.Success) Then
      Dim code, glCat, glSubCat, taxID As String
      code = defaults.CurrencyCode
      glCat = defaults.GLCategoryID
      glSubCat = defaults.GLSubCategoryID
      taxID = defaults.TaxID
  End If
End If
```
## See Also
 
* [[BankDefaults]]
* [[WSResultStatus]]