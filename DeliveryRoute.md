Deliveries can be made following predefined routes that those code represent. Delivery routes can then be assigned to orders for delivery. 

## DeliveryRoute

`DeliveryRoute members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>AuthorUserID</td><td>String</td><td>Get the user identifier of the creator of the delivery route. This is only stored at creation time and never updated. The identifier used is the one used by the user for login.
</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 8 characters long.</li></ul></td></tr>
<tr><td>DeliveryRouteID</td><td>String</td><td>Get the identifier of a delivery route.</td><td><ul><li>Cannot be null or empty.</li><li>Cannot be longer than 50 characters long.</li><li>Must be upper case.</li></ul></td></tr>
<tr><td>Description</td><td>String</td><td>Get/Set the description of a delivery route.</td><td><ul><li>Cannot be null.</li><li>Cannot be longer than 50 characters long.</li></ul></td></tr>
<tr><td>IsDefault</td><td>Boolean</td><td>Get/Set a flag indicating whether the delivery route is the delivery route by default or not.</td><td><ul></ul></td></tr>
