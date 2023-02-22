This structure represents a single currency history record.

## CurrencyHistory

`CurrencyHistory members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr><td>CurrencyHistoryID</td><td>Int32</td><td>The unique currency history identifier</td></tr>
<tr><td>ExchangeRate</td><td>Decimal</td><td>The exchange rate between the currency and the system base currency. (>0)</td></tr>
<tr><td>Date</td><td>DateTime</td><td>The date and time when this currency was updated.</td></tr>
<tr><td>CurrencyCode</td><td>String</td><td>The unique currency code. This does not have to be an iso currency code.</td></tr>
<tr><td>UserID</td><td>String</td><td>The User ID in the system who updated the currency at this moment in time.</td></tr>
<tr><td>CurrencyID</td><td>String</td><td>Always 0.</td></tr>
<tr><td>CurrencyID</td><td>Boolean</td><td>Always False as this is a history record only.</td></tr>
</table>