Delete a customer account according to its code.
* If the Feature switch, IsBackToBackOrdering is enabled and the account is a Franchise, the account cannot be deleted and an error will be returned.
* If the accounts is link to either a transaction, an invoice, an order, a quote, an item price, it cannot be deleted.

## Declaration

### `C#`

```c#
public WSResultStatus DeleteCustomerByCode(string token, String customerCode)
```
 
### `Visual Basic`

```vb
Public Function DeleteCustomerByCode(ByVal token As String, ByVal customerCode As String) As WSResultStatus
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>customerCode</td><td>String</td><td>The customer account code linked to the customer account that is to be deleted.</td>
</table>

[DeleteCustomerByCode](https://github.com/accountsIQ/API-Wiki/wiki/DeleteCustomerByCode)
[DeleteCustomerById](https://github.com/accountsIQ/API-Wiki/wiki/DeleteCustomerById)
[DeleteSupplierByCode](https://github.com/accountsIQ/API-Wiki/wiki/DeleteSupplierByCode)
[DeleteSupplierById](https://github.com/accountsIQ/API-Wiki/wiki/DeleteSupplierById)
