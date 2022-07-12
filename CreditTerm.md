Credit terms are associated with customer and supplier accounts. They determine at an account level what is the duration of the credit accorded to/by the customer/supplier before payment.

## CreditTerm

`CreditTerm members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>CreditTermID</td><td>String</td><td>Get/Set the code of uniquely identifying the credit term.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr>
<tr><td>CreditTerm</td><td>String</td><td>Get/Set the description of a the credit term.</td><td><ul>
<li>Cannot be null.</li><li>Cannot be longer than 200 characters long.</li></li></ul></td></tr>
<tr><td>CreditDays</td><td>Int32</td><td>Get/Set the number of credit days associated with the credit term.
</td><td><ul><li>Cannot be negative.</li><li>Cannot be more than a 255.</li></ul></td></tr>
<tr><td>EndOfMonth</td><td>Boolean</td><td>Flag indicating whether to start counting the credit days from the invoicing date or from the end of the month following the invoicing date.</td><td><ul>
</table>

```
## See Also

* [[GetCreditTermList]]
