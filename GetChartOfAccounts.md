The `GetChartOfAccounts` function retrieves a list of all financial accounts in the general ledger for the current company.
## Declaration

### `C#`

```c#
public WSResult2<WSChartOfAccountLine[]> GetChartOfAccounts(string token)
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

## Example
The following example gets all the accounts for a company and outputs each of the and their details to the console.

### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
String transactionId = "1234";
if( auth != null )
{
    WSResult2OfArrayOfWSAllocationTransactionDTO result = ws.GetAllocationsByTransactionId(auth, transactionId);
    if (result.Result.FirstOrDefault() == null)
    {
       Console.WriteLine($" No allocations for id {transactionId}");
    }
    else
    {
        var allocationTransactions = result.Result.FirstOrDefault().AllocationEntries.ToList();

        allocationTransactions.ForEach(y =>
            Console.WriteLine($"Allocation Id: {y.AllocationId} " +
            $"\nAllocation Date: {y.AllocationDate} " +
            $"\nAllocation Amount: {y.AllocationAmount} " +
            $"\nAllocation Type: {y.AllocatedToTransactionType} " +
            $"\nExternal Ref: {y.AllocatedToExternalReference}" +
            $"\nInternal Number: {y.AllocatedToInternalNumber}" +
            $"\nAllocated to Transaction Id: {y.AllocatedToTransactionID}" +
            $"\r\n----------------------------------\r\n"));
    }
    Console.ReadLine();
}
```
## See Also

* [[GetChartOfAccountsLine]]
