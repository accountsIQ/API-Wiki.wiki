The `GetBankAccountBalance` function returns the balance of the bank account, in the currency of the bank account, at a given point in time.

## Declaration

### `C#`

```c#
public WSResult2OfWSBankAccountBalance GetBankAccountBalance(string token, string bankGlAccountCode, DateTime pointInTime)
```
 
### `Visual Basic`

```vb
Public Function GetBankAccountBalance(ByVal token As String, ByVal bankGlAccountCode as String, ByVal pointInTime As DateTime) As WSResult2OfWSBankAccountBalance 
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>bankGlAccountCode</td><td>String</td><td>The GL Account code associated with the given bank.</td></tr>
<tr><td>pointInTime</td><td>DateTime</td><td>The date at which the balance should be retrieved.</td></tr>
</table>

## Example
The following example retrieves the balance of the bank 6010:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
  WSResult2OfWSBankAccountBalance result = this.ws.GetBankAccountBalance(this.auth, "6010", DateTime.Now);
  Console.WriteLine(String.Format("Balance for {0} at {1}: {2}", "6010", DateTime.Now, result.Result.Balance);
}
``` 