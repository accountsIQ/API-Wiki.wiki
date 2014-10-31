These codes represent the different possible errors reported by the web service during execution of the requests.

<table>
<tr><th>Code</th><th>Value</th><th>Description</th></tr>
<tr><td>SUCCESS</td><td>0x0000</td><td>Success</td>
<tr><td>UNKNOWN</td><td>0x0001</td><td>An unknown error happened.</td>
<tr><td>READ_ONLY</td><td>0x0002</td><td>Read-only property.</td>
</table>

## ItemGroup

<table>
<tr><th>Code</th><th>Value</th><th>Description</th></tr>
<tr><td>ITEMGROUP_ID_IS_NULL</td><td>0x0100</td><td>The item group identifier cannot be NULL.</td>
<tr><td>ITEMGROUP_ID_IS_EMPTY</td><td>0x0101</td><td>The item group identifier cannot be empty.</td>
<tr><td>ITEMGROUP_ID_IS_TOO_LONG</td><td>0x0102</td><td>The item group identifier cannot be more than 50 characters long.</td>
<tr><td>ITEMGROUP_ID_IS_NOT_UPPERCASE</td><td>0x0103</td><td>The item group identifier must be upper case.</td>
<tr><td>ITEMGROUP_DESCRIPTION_IS_NULL</td><td>0x0104</td><td>The item group description cannot be NULL.</td>
<tr><td>ITEMGROUP_DESCRIPTION_IS_TOO_LONG</td><td>0x0105</td><td>The item group description cannot be more than 50 characters long.</td>
<tr><td>ITEMGROUP_ID_DOES_NOT_EXIST</td><td>0x0106</td><td>The specified item group identifier does not exist. Please create it first before attempting to use it.</td>
</table>
```

<tr><td>ITEMSUBGROUP_ID_IS_NULL</td><td>0x0200</td><td>The item sub-group identifier cannot be NULL.</td>
<tr><td>ITEMSUBGROUP_ID_IS_EMPTY</td><td>0x0201</td><td>The item sub-group identifier cannot be empty.</td>
<tr><td>ITEMSUBGROUP_ID_IS_TOO_LONG</td><td>0x0202</td><td>The item sub-group identifier cannot be more than 50 characters long.</td>
<tr><td>ITEMSUBGROUP_ID_IS_NOT_UPPERCASE</td><td>0x0203</td><td>The item sub-group identifier must be upper case.</td>
<tr><td>ITEMSUBGROUP_DESCRIPTION_IS_NULL</td><td>0x0204</td><td>The item sub-group description cannot be NULL.</td>
<tr><td>ITEMSUBGROUP_DESCRIPTION_IS_TOO_LONG</td><td>0x0205</td><td>The item sub-group description cannot be more than 50 characters long.</td>
<tr><td>ITEMSUBGROUP_ID_DOES_NOT_EXIST</td><td>0x0206</td><td>The specified item sub-group identifier does not exist. Please create it first before attempting to use it.</td>
<tr><td>LOCATION_ID_IS_NULL</td><td>0x0300</td><td>The location identifier cannot be NULL.</td>
<tr><td>LOCATION_ID_IS_EMPTY</td><td>0x0301</td><td>The location identifier cannot be empty.</td> 
<tr><td>LOCATION_ID_IS_TOO_LONG</td><td>0x0302</td><td>The location identifier cannot be more than 50 characters long.</td> 
<tr><td>LOCATION_ID_IS_NOT_UPPERCASE</td><td>0x0303</td><td>The location identifier must be upper case.</td> 
<tr><td>LOCATION_DESCRIPTION_IS_NULL</td><td>0x0304</td><td>The location description cannot be NULL.</td> 
<tr><td>LOCATION_DESCRIPTION_IS_TOO_LONG</td><td>0x0305</td><td>The location description cannot be more than 50 characters long.</td> 
<tr><td>LOCATION_ID_DOES_NOT_EXIST</td><td>0x0306</td><td>The specified location identifier does not exist. Please create it first before attempting to use it.</td> 
<tr><td>SUBLOCATION_ID_IS_NULL</td><td>0x0400</td><td>The sub-location identifier cannot be NULL.</td> 
<tr><td>SUBLOCATION_ID_IS_EMPTY</td><td>0x0401</td><td>The sub-location identifier cannot be empty.</td> 
<tr><td>SUBLOCATION_ID_IS_TOO_LONG</td><td>0x0402</td><td>The sub-location identifier cannot be more than 50 characters long.</td> 
<tr><td>SUBLOCATION_ID_IS_NOT_UPPERCASE</td><td>0x0403</td><td>The sub-location identifier must be upper case.</td> 
<tr><td>SUBLOCATION_ID_DOES_NOT_EXIST</td><td>0x0405</td><td>The specified sub-location identifier does not exist. Please create it first before attempting to use it.</td> 
<tr><td>ITEMTYPE_ID_IS_NULL</td><td>0x0500</td><td>The item type identifier cannot be NULL.</td>
<tr><td>ITEMTYPE_ID_IS_EMPTY</td><td>0x0501</td><td>The item type identifier cannot be empty.</td> 
<tr><td>ITEMTYPE_ID_IS_TOO_LONG</td><td>0x0502</td><td>The item type identifier cannot be more than 50 characters long.</td>
<tr><td>ITEMTYPE_ID_IS_NOT_UPPERCASE</td><td>0x0503</td><td>The item type identifier must be upper case.</td>
<tr><td>ITEMTYPE_DESCRIPTION_IS_NULL</td><td>0x0504</td><td>The item type description cannot be NULL.</td>
<tr><td>ITEMTYPE_DESCRIPTION_IS_TOO_LONG</td><td>0x0505</td><td>The item type description cannot be more than 50 characters long.</td>
<tr><td>ITEMTYPE_ID_DOES_NOT_EXIST</td><td>0x0506</td><td>The specified item type identifier does not exist. Please create it first before attempting to use it.</td> 
</table> 

<tr><td>STOCKITEM_ID_IS_NULL</td><td> 0x0600</td><td> The stock item identifier cannot be NULL.</td>  
<tr><td>STOCKITEM_ID_IS_EMPTY</td><td> 0x0601</td><td> The stock item identifier cannot be empty.</td>  
<tr><td>STOCKITEM_ID_IS_TOO_LONG</td><td> 0x0602</td><td> The stock item identifier cannot be more than 50 characters long.</td>  
<tr><td>STOCKITEM_ID_IS_NOT_UPPERCASE</td><td>0x0603</td><td> The stock item identifier must be upper case.</td>  
<tr><td>STOCKITEM_DESCRIPTION_IS_NULL</td><td>0x0604</td><td> The stock item description cannot be NULL.</td>  
<tr><td>STOCKITEM_DESCRIPTION_IS_TOO_LONG</td><td>0x0605</td><td> The stock item description cannot be more than 50 characters long.</td>  
<tr><td>STOCKITEM_MARGIN_IS_NEGATIVE</td><td>0x0606</td><td> The stock item margin cannot be less than 0%.</td> 
<tr><td>STOCKITEM_URN_IS_NULL</td><td>0x0607</td><td> The stock item Universal Resource Number cannot be NULL.</td>  
<tr><td>STOCKITEM_URN_IS_EMPTY</td><td>0x0608</td><td> The stock item Universal Resource Number cannot be empty.</td>  
<tr><td>STOCKITEM_URN_IS_TOO_LONG</td><td>0x0609</td><td> The stock item Universal Resource Number cannot be more than 50 characters long. 
<tr><td>STOCKITEM_PRICE_IS_NEGATIVE</td><td>0x060A</td><td> The stock item price cannot be negative.</td>  
<tr><td>STOCKITEM_ID_DOES_NOT_EXIST</td><td>0x060B</td><td> The specified stock item identifier does not exist. Please create it before attempting to use it.</td> 



