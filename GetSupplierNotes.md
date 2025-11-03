The `GetSupplierNotes` function retrieves a list of Notes for a list [[Supplier]] given supplier codes from an entity. 

## Declaration
### `C#` 

```c#
public WSResult2OfSupplier GetSupplierNotes(string token, string[] suppliercodes)
```
 


### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>supplierCodes</td><td>String array</td><td>The list of codes for the suppliers to retrieve notes for.</td></tr>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = "";// See Authentication page for more
if (auth != null)
{
  WSResult2OfArrayOfAccountNotesDTO wssupplierNotes = ws.GetSupplierNotes(auth, "TESTINTEGR");

    foreach(var accounts in wssupplierNotes.Result)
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

[[Supplier]]  
[[AccountNotesDTO]]  
[[NoteDTO]]  