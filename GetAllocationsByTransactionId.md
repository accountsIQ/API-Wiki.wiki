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
<tr><td>Token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>TransactionId</td><td>String</td><td>The Id linked to the allocation that will be retrieved</td></tr>
</table>

## Example
The following example retrieves the list of all allocation transactions linked to the specified transaction Id:

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
Srring transactionId = 1234;
if( auth != null )
{
    WSResult2OfArrayOfWSAllocationTransactionDTO result = ws.GetAllocationsByTransactionId(auth, transactionId );
}
``` 