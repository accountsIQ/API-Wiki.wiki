The `GetCustomerNotes` function retrieves a list of Notes for a list [[Customer]] given customer codes from an entity. 

## Declaration
### `C#` 

```c#
public WSResult2OfArrayOfAccountNotesDTO GetCustomerNotes(string token, string[] customercodes)
```
 


### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>customerCodes</td><td>String array</td><td>The list of codes for the customer to retrieve notes for.</td></tr>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = "";// See Authentication page for more
if (auth != null)
{
  WSResult2OfArrayOfAccountNotesDTO wcustomerNotes = ws.GetCustomerNotes(auth, "TESTINTEGR");

    foreach(var accounts in wsCustomerNotes.Result)
    {
        foreach(var accounts in noteNoCustomerExists.Result)
        {
            Console.WriteLine(accounts.AccountCode);
            foreach (var note in accounts.Notes)
            {
                Console.WriteLine(note.Note);
                Console.WriteLine(note.UserID);
                Console.WriteLine(note.CreationDate);
            }
        }
    }
}
```

## See Also

[[Customer]]  
[[AccountNotesDTO]]  
[[NoteDTO]]  