The `GetCreditNotesByCustomerCode` function retrieves a list of Sales `CreditNotes` that have been created for a given customer. 

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfCreditNote GetCreditNotesByCustomerCode(string token, string customerCode)
```
### `Visual Basic`

```vb
Public Function GetCreditNotesByCustomerCode(ByVal token As String, ByVal customerCode As String) As WSResult2OfArrayOfCreditNote
```

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td>
<tr><td>customerCode</td><td>String</td><td>Code of the customer to retrieve the CreditNotes of.</td>
</table>

## Example
### `C#`

```c# 
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if (auth != null)
{
    WSResult2OfArrayOfCreditNote CreditNotes = ws.GetCreditNotesByCustomer(auth, "TESTINTEGR");
    // Use the CreditNotes
}
``` 
### `Visual Basic`

```vb
Dim ws As New Integration

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not auth Is Nothing) Then
    Dim CreditNotes As WSResult2OfArrayOfCreditNote = ws.GetCreditNotesByCustomerCode(Me.auth, "TESTINTEGR")
    If ((CreditNotes.Status = OperationStatus.Success) AndAlso (Not CreditNotes.Result Is Nothing)) Then
        Dim CreditNote As CreditNote
        For Each CreditNote In CreditNotes.Result
          ' Use the CreditNote
        Next
    End If
End If
```
## See Also

* [[CreditNote]]
* [[WSResultStatus]]