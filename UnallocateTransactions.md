The `UnallocateTransaction` method deallocates an allocation between two outstanding transactions.


## Declaration

### `C#`

```c#
 public WSResult2<WSResultStatus[]> UnallocateTransactions(String token, int[] transactionIDs)
```
 
### `Visual Basic`

```vb
Public Function AllocateTransactions(ByVal token As String, ByVal transactionID_1 As Integer, ByVal transactionID_2 As Integer, ByVal allocationReference As String, ByVal allocationAmount As Decimal, ByVal allocationDate As DateTime) As WSResultStatus
```
## Parameter List

Here is the parameter list required to use the function:

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>transactionIDS</td><td>Int32</td><td>Array of transaction ids to unallocate.</td>
</table>
 
`Note`: 
The outstanding amount on each transaction must be greater or equal to the allocated amount.
  
## Examples

The following example unallocates an allocation. 



### `C#`

```c# 
// Integration is the reference to the accountsIQ web service
Integration ws = new Integration();

// Try to login using the entity ID, the integrator partner key and the user provided key
string auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  // Get the transaction ID from some listing method
  int transactionToUnallocateTid = 2091;
  var idsToUnallocate = new List<int>();
  idsToUnAllocate.Add(transactionToUnallocateTid);

  // Proceed to unallocate an allocated transaction.
  WSResultStatus result = ws.UnallocateTransactions(auth, idsToUnAllocate.ToArray());
  if (result.Status == OperationStatus.Success)
  {
      // The operation succeeded
  }
  else if (result.HasExpired)
  {
      // The login has expired. Log the user in again.
  }
  else if (result.Status == OperationStatus.Failure)
  {
      // The operation failed.
      // The ErrorCode field will provide more information as to what is the cause of the failure.
  }
}
else
{
  // The login failed. For security reasons, we cannot give more information on what went wrong.
  // The most likely cause is an incorrect user key or an expired partner key.

  // Put here your error handling for invalid login. Either one of the three piece of information can be incorrect.
}
``` 

## See Also

* [[WSResultStatus]]