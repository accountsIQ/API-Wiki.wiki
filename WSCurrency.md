This structure represents a single currency.

## WSCurrency

`WSCurrency members`

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr><td>CurrencyID</td><td>Int32</td><td>The unique currency identifier</td></tr>
<tr><td>CurrencyCode</td><td>String</td><td>The unique currency code. This does not have to be an iso currency code.</td></tr>
<tr><td>IsBaseCurrency</td><td>Boolean</td><td>True for the system base currency. False for every other currencies. There can only be one and exactly one base currency.</td></tr>
<tr><td>ExchangeRate</td><td>Decimal</td><td>The exchange rate between the currency and the system base currency. (>0)</td></tr>
<tr><td>Symbol</td><td>String</td><td>The (optional) currency symbol (£ for British Pound for instance).</td></tr>
<tr><td>Units</td><td>String</td><td>The (optional) currency sub-units (cents for Euro for instance).</td></tr>
<tr><td>LastModifiedDate</td><td>DateTime</td><td>The date and time of last modification of the currency.</td></tr>
</table>