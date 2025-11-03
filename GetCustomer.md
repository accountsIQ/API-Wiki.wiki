The `GetCustomer`function retrieves a single [[Customer]] given its customer code from an entity. 

## Declaration
### `C#` 

```c#
public WSResult2OfCustomer GetCustomer(string token, string customerCode)
```
 
### `Visual Basic`

```vb
Public Function GetCustomer(ByVal token As String, ByVal customerCode As String) As WSResult2OfCustomer
```

### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>customerCode</td><td>string</td><td>The code of the customer to retrieve.</td></tr>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = "";// See Authentication page for more
if (auth != null)
{
  WSResult2OfCustomer wscustomer = ws.GetCustomer(auth, "TESTINTEGR");
  Customer customer = wscustomer.Result;
}
```
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = "" // See Authentication page for more
If (Not Me.auth Is Nothing) Then
  Dim customer As Customer = Me.ws.GetCustomer(Me.auth, "TESTINTEGR").Result
End If
```
## See Also

[[Customer]]  
[[WSResultStatus]]  
[[GetCustomerNotes]]