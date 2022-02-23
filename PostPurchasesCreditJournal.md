The `PostPurchasesCreditJournal` function posts a ledger journal. 

## Declaration

### `C#`

```c#
public WSResultStatus PostPurchasesCreditJournal(String token, WSLedgerJournal journal)
```
## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>journal</td><td>WSLedgerJournal</td><td>The journal to be posted.</td>
</table>

## Example
### `C#`

```c#
            Integration ws = new Integration();
            String auth = ws.Login(entityID, partnerKey, userKey);
            if (auth != null)
            {
                var wsledsgerJournal = new WSLedgerJournal();
                wsledsgerJournal.AccountCode = "AMAZ01";
                wsledsgerJournal.ExchangeRate = 1;
                wsledsgerJournal.JournalNumber = "Example journal";
                wsledsgerJournal.TransactionDate = DateTime.Now;
                wsledsgerJournal.Lines = new WSLedgerJournalLine[2];
                wsledsgerJournal.Lines[0] = new WSLedgerJournalLine()
                {
                    Amount = 200,
                    BankExchangeRate = 1,
                    DepartmentID = "Dept 1",
                    Description = "An example line in a jounal",
                    GLAccountCode = "10000"
                };
                wsledsgerJournal.Lines[1] = new WSLedgerJournalLine()
                {
                    Amount = 15,
                    BankExchangeRate = 1,
                    DepartmentID = "Dept 1",
                    Description = "Another example line in a jounal",
                    GLAccountCode = "10000"
                };

                var result = ws.PostPurchasesCreditJournal(auth, wsledsgerJournal);
               
                Console.WriteLine(
                    $"Result status: {result.Status} " + 
                    $"\r\n----------------------------------\r\n"); if (auth != null)
            {
                var wsledsgerJournal = new WSLedgerJournal();
                wsledsgerJournal.AccountCode = "AMAZ01";
                wsledsgerJournal.ExchangeRate = 1;
                wsledsgerJournal.JournalNumber = "Example journal";
                wsledsgerJournal.TransactionDate = DateTime.Now;
                wsledsgerJournal.Lines = new WSLedgerJournalLine[2];
                wsledsgerJournal.Lines[0] = new WSLedgerJournalLine()
                {
                    Amount = 200,
                    BankExchangeRate = 1,
                    DepartmentID = "Dept 1",
                    Description = "An example line in a jounal",
                    GLAccountCode = "10000"
                };
                wsledsgerJournal.Lines[1] = new WSLedgerJournalLine()
                {
                    Amount = 15,
                    BankExchangeRate = 1,
                    DepartmentID = "Dept 1",
                    Description = "Another example line in a jounal",
                    GLAccountCode = "10000"
                };

                var result = ws.PostPurchasesCreditJournal(auth, wsledsgerJournal);
               
                Console.WriteLine(
                    $"Result status: {result.Status} " + 
                    $"\r\n----------------------------------\r\n");
}
```
## See Also
 
* [[WSLedgerJournal]]
* [[WSLedgerJournalLine]]