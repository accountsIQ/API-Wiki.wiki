The `GetInvoicesBySupplierCode` function retrieves a list of Purchases Invoices that have been created for a given Supplier. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfInvoice GetInvoicesBySupplierCode(string token, string SupplierCode)
```
 
### `Visual Basic`

```vb
Public Function GetInvoicesBySupplierCode(ByVal token As String, ByVal SupplierCode As String) As WSResult2OfArrayOfInvoice
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>SupplierCode</td><td>String</td><td>Code of the Supplier to retrieve the invoices of.</td>
</table> 

## Example
### `C#`

```c# 
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
    WSResult2OfArrayOfInvoice invoices = ws.GetInvoicesBySupplier(auth, "TESTINTEGR");
    // Use the invoices
}
``` 
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not auth Is Nothing) Then
    Dim invoices As WSResult2OfArrayOfInvoice = ws.GetInvoicesBySupplierCode(Me.auth, "TESTINTEGR")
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