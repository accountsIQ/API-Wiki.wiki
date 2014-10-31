`CreateGeneralJournal` and post it to the transaction table.

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>GeneralJournal</td><td>The session token retrieved during authentication.</td>
<tr><td>journal</td><td>String</td><td>The general journal to post into the entity.</td>
</table>

## Example
### `C#`

```c#
Integration ws = new Integration();

String auth = ws.Login(entityID, partnerKey, userKey);
if( auth != null )
{
      GeneralJournal journal = new GeneralJournal
      {
          ExternalReference = "TEST",
          InternalReference = "T000012",
          TransactionDate = DateTime.Now.AddDays( 2.0 ),
          Lines = new GeneralJournalLine[]
          {
              new GeneralJournalLine { GLAccountCode = "1000", Amount = 100.0M, Description = "Description" }
          }
      };

      WSResultStatus status = ws.CreateGeneralJournal( auth, journal );
      Assert.AreEqual( OperationStatus.Failure, status.Status );

      journal.Lines = new GeneralJournalLine[] 
      { 
          new GeneralJournalLine { GLAccountCode = "1000", Amount = 100.0M, Description = "Description" },
          new GeneralJournalLine { GLAccountCode = "2000", Amount = -100.0M, Description = "Description" }
      };

      status = ws.CreateGeneralJournal( auth, journal );
      Assert.AreEqual( OperationStatus.Success, status.Status );
}
``` 
### `Visual Basic`

```vb
Dim ws As New Integration_1_1

Dim auth As String = ws.Login(entityID, partnerKey, userKey)
If (Not Me.auth Is Nothing) Then
  Dim journal As New GeneralJournal
  journal.ExternalReference = "TEST"
  journal.InternalReference = "T000012"
  journal.TransactionDate = DateTime.Now.AddDays(2)
  Dim lines As GeneralJournalLine() = New GeneralJournalLine(1  - 1) {}
  Dim line As New GeneralJournalLine
  line.GLAccountCode = "1000"
  line.Amount = 100.0
  line.Description = "Description"
  lines(0) = line
  journal.Lines = lines
  Dim journal As GeneralJournal = journal
  Dim status As WSResultStatus = Me.ws.CreateGeneralJournal(Me.auth, journal)
  Assert.AreEqual(Of OperationStatus)(OperationStatus.Failure, status.Status)

  lines = New GeneralJournalLine(2  - 1) {}
  line = New GeneralJournalLine
  line.GLAccountCode = "1000"
  line.Amount = 100.0
  line.Description = "Description"
  lines(0) = line

  line =  New GeneralJournalLine
  line.GLAccountCode = "2000"
  line.Amount = -100.0
  line.Description = "Description"
  lines(1) = line
  journal.Lines = lines
  status = Me.ws.CreateGeneralJournal(Me.auth, journal)
  Assert.AreEqual(Of OperationStatus)(OperationStatus.Success, status.Status)

End If
```
## See Also

* [[GeneralJournal]]
* [[WSResultStatus]]