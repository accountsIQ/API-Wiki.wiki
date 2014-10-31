The `GetTransaction` function retrieves an existing transaction from the system given its unique transaction identifier. 

## Declaration

### `C#`

```c#
public WSResult2OfTransaction GetTransaction(string token, int transactionID)
```
 
### `Visual Basic`

```vb
Public Function GetTransaction(ByVal token As String, ByVal transactionID As Integer) As WSResult2OfTransaction
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>transactionID</td><td>Int32</td><td>Unique identifier of the transaction to retrieve.</td>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
  WSResult2OfTransaction transaction = ws.GetTransaction(auth, 1);
  Assert.IsTrue(transaction.Status == OperationStatus.Success);
}
```
 
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Assert.IsTrue((Me.ws.GetTransaction(Me.auth, 1).Status = OperationStatus.Success))
End If
```
## See Also

* [[Transaction]]
* [[WSResultStatus]]