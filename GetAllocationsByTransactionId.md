The `GetAllocationsForTransactionsCreatedBetween` function returns the list of allocations filtered by creation dates.

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfWSAllocationTransactionDTO GetAllocationsByTransactionId(string token, string transactionId)
```
 
### `Visual Basic`

```vb
Public Function GetAllocationsByTransactionId(ByVal token As String, ByVal transactionId as String) As WSResult2OfArrayOfWSAllocationTransactionDTO
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>Token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>TransactionId</td><td>String</td><td>The Id linked to the allocation that will be retrieved.</td></tr>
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
    WSResult2OfArrayOfWSAllocationTransactionDTO result = ws.GetAllocationsByTransactionId(auth, transactionId);
}
``` 