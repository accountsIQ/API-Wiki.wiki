The `AttachDocument` function will attach a document to a record (it could be a transaction, customer, supplier, and many other master types).
Once you've attached a document, it will be visible in the Document Manager feature in the system.

## Declaration

### `C#`

```c#
public WSResultStatus AttachDocument(String token, WSDocument document)
``` 

## Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>document</td><td>[[WSDocument]]</td><td>The document to be attached</td></tr>
</table>

## See Also
* [[WSDocument]]
* [[Document-Attachments]]
* [[GetDocument]]
* [[GetAttachedDocumentList]]
* [[WSMasterTypeEnum]]