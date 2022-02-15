The `GetChartOfAccounts` function retrieves a list of all financial accounts in the general ledger for the current company.
## Declaration

### `C#`

```c#
public WSResult2<WSChartOfAccountLine[]> GetChartOfAccounts(string token)
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
</table>

## Example
The following example gets all the accounts for a company and outputs each of the accounts and their details to the console.

### `C#`

```c#
            Integration ws = new Integration();

            String auth = ws.Login(entityID, partnerKey, userKey);

            if (auth != null)
            {
                WSResult2OfArrayOfWSChartOfAccountLine result = ws.GetChartOfAccounts(auth);
                var listOfAccounts = result.Result;
                if (result.Result.FirstOrDefault() == null)
                {
                    Console.WriteLine($" No accounts found.");
                }

                foreach(var account in listOfAccounts)
                {
                    Console.WriteLine($"AccountType: {account.AccountType} " +
                        $"\nBalanceSheetType: {account.BalanceSheetType} " +
                        $"\nCode: {account.Code} " +
                        $"\nCurrencyCode: {account.CurrencyCode} " +
                        $"\nDefaultTaxID: {account.DefaultTaxID}" +
                        $"\nDepartmentID: {account.DepartmentID}" +
                        $"\nDescription: {account.Description}" +
                        $"\nGLCategory: {account.GLCategory}" +
                        $"\nGLCategoryID: {account.GLCategoryID}" +
                        $"\nGLCategoryTypeDescription: {account.GLCategoryTypeDescription}" +
                        $"\nGLCategoryTypeID: {account.GLCategoryTypeID}" +
                        $"\nGLGroup: {account.GLGroup}" +
                        $"\nGLGroupID: {account.GLGroupID}" +
                        $"\nGLSubCategory: {account.GLSubCategory}" +
                        $"\nGLSubCategoryID: {account.GLSubCategoryID}" +
                        $"\nIsActive: {account.IsActive}" +
                        $"\nIsDepartmental: {account.IsDepartmental}" +
                        $"\r\n----------------------------------\r\n");
                }
                Console.ReadLine();
            }
            
```
## See Also

* [[WSGetChartOfAccountsLine]]
