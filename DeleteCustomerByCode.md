The `CheckSupplierDefaultsValidity` function indicates whether the Supplier defaults currently saved in the system are valid or not. They could be invalid following an import which changed all GL categories and tax codes for example. 

This way, it is possible to determine whether the defaults are correct and can be used to create new codes or need to be adjusted with the `GetSupplierDefaults`/`SaveSupplierDefaults` methods. 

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
