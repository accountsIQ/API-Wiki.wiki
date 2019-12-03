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
<tr><td>fromCreationDate</td><td>String</td><td>The starting creation date from which the transactions are considered.</td></tr>
<tr><td>toCreationDate</td><td>String</td><td>The ending creation date until which the transactions are considered.</td></tr>
<tr><td>skip</td><td>String</td><td>The number of transactions to skip.</td></tr>
</table>

## Example
The following example retrieves the list of all allocation transactions between the date range, and the first 10 transactions are being skipped:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
    WSResult2OfArrayOfWSAllocationTransactionDTO result = ws.GetAllocationsForTransactionsCreatedBetween(auth, DateTime.Now.AddDays(-5), DateTime.Now.AddDays(1), 10);
}
``` 