Stock items can be put into different locations. A location is usually something similar to a warehouse or a shop. For a more refined classification, it is necessary to use the combination of locations and sub-locations.

## Location

`Location members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>LocationID</td><td>String</td><td>Get the identifier of an item group.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the description of an item group.</td><td><ul><li>Cannot be null.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get the user identifier of the creator of the item group. This is only stored at creation time and never updated. The identifier used is the one used by the user for login.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 8 characters long.</li></ul></td></tr>
<tr><td>UpdateOnHand</td><td>Boolean</td><td>Get/Set the flag indicating whether stock movement should be tracked on the location. If the UpdateOnHand flag is not set, any stock movement on any stock item involving the location will not update the on hand quantity.</td><td><ul></ul></td></tr> 
<tr><td>LastChangedDate</td><td>DateTime</td><td>Get the latest modification date. `Caution:` The latest modification date does not exists before creation.</td><td><ul></ul></td></tr>