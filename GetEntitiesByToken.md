`Note:` 
This method is to be used for performance reasons when creating a set of new `CreditNote` records in bulk. Creating `CreditNotes` in a bulk limits the amount of time spent in network traffic and SOAP XML serialization/deserialization. The attainable throughput is about 100 times the throughput of `SaveCreditNote` function.  

## Declaration

### `C#`

```c#
public WSResult2OfArrayOfWSResultStatus CreateCreditNotesGetBackCreditNoteIDs(string token, CreditNote[] CreditNotes, out int[] CreditNoteIDs)
```
 



## Example
### `C#`


## See Also

* [[Customer]]
* [[CreditNote]]
* [[WSResultStatus]]