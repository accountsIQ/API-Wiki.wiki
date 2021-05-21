There are two different result class returned by the API calls: WSResultStatus and WSResult2OfXXXX where XXXX is the type of real result. 

## WSResultStatus

This class is returned by web service calls where a modifying action is executed such as Save, Update or Create; the value returned reflects the status of the operation.

When you use a method the you should check the Status field - if its not Success or Created (for new items) then you should examine the ErrorMesssage to see details of the failure.


The following table presents the different properties available on class.

`Note`: 
All properties are read-only. 

<table>
<tr><th>Property</th><th>Type</th><th>Description</th></tr>
<tr><td>ErrorCode</td><td>VisorExceptionCodes</td><td>Please refer to the VisorExceptionCodes list for a precise description of each code.</td>
<tr><td>ErrorMessage</td><td>String</td><td>The message associated with any error that happened.</td>
<tr><td>HasExpired</td><td>Boolean</td><td>If this flag is set, the token has expired. You need to re-login before attempting to call the web service again.</td>
<tr><td>Status</td><td>OperationStatus</td><td><br>The Status can be any of the of the following:<br><br><table>
<tr><td>Success</td><td>The operation was successful.</td>
<tr><td>Failure</td><td>The operation has failed. The state of the system should be unchanged.</td>
<tr><td>Created</td><td>The Save operation was successful, a new object was created.</td>
<tr><td>NotCreated</td><td>The Save operation failed: the object did not already exist on the database and the create flag was off.</td>
<tr><td>Conflicted</td><td>The Save operation failed: a more recent entry was present in the system.</td>
<tr><td>Unknown</td><td>The operation failed for an internal unknown reason.</td></table></table>

## WSResult2OfT

This class is returned by web service calls where a retrieving action is executed such as Load, GetList... 

The following table presents the different properties available on class.

`Note`:
All properties are read-only.

<table>
<tr><th>Property</th><th>Type</th><th>Description</th></tr>
<tr><td>ErrorCode</td><td>VisorExceptionCodes</td><td>Please refer to the VisorExceptionCodes list for a precise description of each code.</td>
<tr><td>ErrorMessage</td><td>String</td><td>The message associated with any error that happened.</td>
<tr><td>HasExpired</td><td>Boolean</td><td>If this flag is set, the token has expired. You need to re-login before attempting to call the web service again.</td>
<tr><td>Result</td><td>T</td><td>Contains the result of the operation.</td>
<tr><td>Status</td><td>OperationStatus</td><td><br>The Status can be any of the of the following:<br><br><table>
<tr><td>Success</td><td>The operation was successful.</td>
<tr><td>Failure</td><td>The operation has failed. The state of the system should be unchanged.</td>
<tr><td>Created</td><td>The Save operation was successful, a new object was created.</td>
<tr><td>NotCreated</td><td>The Save operation failed: the object did not already exist on the database and the create flag was off.</td>
<tr><td>Conflicted</td><td>The Save operation failed: a more recent entry was present in the system.</td>
<tr><td>Unknown</td><td>The operation failed for an internal unknown reason.</td></table></table>