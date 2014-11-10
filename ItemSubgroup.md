Item groups and sub-groups can be used to classify stock items into a two-level "hierarchy". This allows for a per item, sub-group or group reporting. 

`Note:`
Item group and sub-group are independent from each other. They do not form a real hierarchy.

For example, using the following groups: food and drink; and using the following sub-groups: hot and cold. The stock items can now be categorised into (food,hot), (food, cold), (drink, hot), (drink, cold). 
 
## ItemSubgroup

`ItemSubgroup members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>ItemSubgroupID</td><td>String</td><td>Get the identifier of an item sub-group.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the description of an item sub-group.</td><td><ul><li>Cannot be null.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get the user identifier of the creator of the item sub-group. This is only stored at creation time and never updated. The identifier used is the one used by the user for login.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 8 characters long.</li></ul></td></tr>
<tr><td>LastChangedDate</td><td>DateTime</td><td>Get the latest modification date. `Caution` The latest modification date does not exists before creation.</td><td><ul></ul></td></tr> 

This is only stored at creation time and never updated. The identifier used is the one used by the user for login.
 Cannot be null or empty.
Cannot be longer than 8 characters long.
 

Caution: 
The latest modification date does not exists before creation.