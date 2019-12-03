The `GetAllocationsForTransactionsCreatedBetween` function returns the list of allocations filtered by creation dates.

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfWSAllocationTransactionDTO GetAllocationsForTransactionsCreatedBetween(string token, System.DateTime fromCreationDate, System.DateTime toCreationDate, int skip)
```
 
### `Visual Basic`

```vb
Public Function GetAllocationsForTransactionsCreatedBetween(ByVal token As String, ByVal fromCreationDate As System.DateTime, ByVal toCreationDate As System.DateTime, ByVal skip As Integer) As WSResult2OfArrayOfWSAllocationTransactionDTO
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
</table>

Please see [[WSResult2OfArrayOfWSAllocationTransactionDTO]] for the detail of the return type.

## Example
The following example retrieves the list of all allocation transactions:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
    WSResult2OfArrayOfWSAllocationTransactionDTO result = ws.GetAllocationsForTransactionsCreatedBetween(auth, DateTime.Now.AddDays(-5), DateTime.Now.AddDays(1), 0);
}
``` 