Delete a supplier account according to its account code.
* If the Feature switch, IsBackToBackOrdering is enabled and the account is a Franchise, the account cannot be deleted and an error will be returned.
* If the accounts is link to either a transaction, an invoice, an order, a quote, an item price, it cannot be deleted.

## Declaration

### `C#`

```c#
public WSResultStatus DeleteSupplierByCode(string token, String supplierCode)
```
 
### `Visual Basic`

```vb
Public Function DeleteSupplierByCode(ByVal token As String, ByVal supplierCode As String) As WSResultStatus
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>supplierCode</td><td>String</td><td>The supplier account code linked to the supplier account that is to be deleted.</td>
</table>


## See Also

* [[DeleteCustomerByCode]]
* [[DeleteCustomerById]]
* [[DeleteSupplierByCode]]
* [[DeleteSupplierById]]
