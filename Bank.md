The system integrates banking information via the use of Bank accounts.

## Bank

`Bank Members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>BankID </td><td>Int32</td><td>Get the bank unique identifier.</td></tr>
<tr><td>Code</td><td>String</td><td>Get/Set the bank account code system representation.</td><td><li>Cannot be empty<li>Cannot be longer than 50 characters<li>Must Be Upper Case</li></ul></td></tr>
<tr><td>Name</td><td>String</td><td>Get/Set the bank account name within the system.</td><td><li>Cannot be empty<li>Cannot be longer than 50 characters</li></ul></td></tr>

