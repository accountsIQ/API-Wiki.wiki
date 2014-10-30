The `GetInvoicesByCustomerCode` function retrieves a list of Sales Invoices that have been created for a given customer. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfInvoice GetInvoicesByCustomerCode(string token, string customerCode)
```
### `Visual Basic`

```vb
Public Function GetInvoicesByCustomerCode(ByVal token As String, ByVal customerCode As String) As WSResult2OfArrayOfInvoice
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>customerCode</td><td>String</td><td>Code of the customer to retrieve the invoices of.</td>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
    WSResult2OfArrayOfInvoice invoices = ws.GetInvoicesByCustomer(auth, "TESTINTEGR");
    // Use the invoices
}
```
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not auth Is Nothing) Then
    Dim invoices As WSResult2OfArrayOfInvoice = ws.GetInvoicesByCustomerCode(Me.auth, "TESTINTEGR")
    If ((invoices.Status = OperationStatus.Success) AndAlso (Not invoices.Result Is Nothing)) Then
        Dim invoice As Invoice
        For Each invoice In invoices.Result
          ' Use the invoice
        Next
    End If
End If
```
## See Also

* [[Invoice]]
* [[WSResultStatus]]