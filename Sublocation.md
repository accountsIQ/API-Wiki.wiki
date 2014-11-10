Item location and sub-location are used to tag an item with a location (warehouse, store...) and a sub-location inside this location (line, shelf, bin...)

`Note:`

Location and sub-location are independent from each other. They do not form a hierarchy.

For example, using the following locations: WAREHOUSE1, WAREHOUSE2; and using the following sub-locations: LINE1, LINE2. The stock items can now be labelled with (WAREHOUSE1,LINE1), (WAREHOUSE1,LINE2), (WAREHOUSE2,LINE1), (WAREHOUSE2,LINE2). 
 
## Sublocation

`Sublocation members`



<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>SublocationID</td><td>String</td><td>Get the identifier of a sub-location.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get the user identifier of the creator of the sub-location. This is only stored at creation time and never updated. The identifier used is the one used by the user for login.
</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 8 characters long.</li></ul></td></tr>

This is only stored at creation time and never updated. The identifier used is the one used by the user for login.
 Cannot be null or empty.
Cannot be longer than 8 characters long.
 
