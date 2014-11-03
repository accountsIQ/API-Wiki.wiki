Accounts are Customers or Suppliers. This structure returns information on their financial situation at a given date. 

`Note`: 
The information is only accurate if the stock tracking is activated for all involved stock items, locations and sub-locations. 
 
## AccountBalanceInformation

AccountBalanceInformation members

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr><td>AccountID</td><td>Int32</td><td>Get the identifier of the account whose balance was queried.</td>
<tr><td>AccountCode</td><td>String</td><td>Get the customer or supplier code associated with the account.</td>
<tr><td>AccountType</td><td>String</td><td>"Customer" or "Supplier".</td>
<tr><td>Balance</td><td>Decimal</td><td>Balance of the customer or supplier at the given date.</td>
<tr><td>CreditLimit</td><td>Decimal</td><td>Get the credit limit given to the customer or received from the supplier. 0 if none has been given.</td>
<tr><td>CreditLeft</td><td>Decimal</td><td>Get the amount of credit left at the given date. 0 if the balance is higher than the credit limit.</td>
<tr><td>OverCreditLimitBalance</td><td>Decimal</td><td>Get the overdraft on the credit limit at the given date.</td>
</table>

## See Also

* [[GetAccountBalanceInformation]]