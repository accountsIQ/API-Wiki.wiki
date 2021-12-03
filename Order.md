Presentation of the Order data structure. Orders can be created for customers and suppliers, then be delivered and
invoiced.

## Order

`Order members`

<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Description</th>
        <th>Constraints</th>
    </tr>
    <tr>
        <td>AccountAddress1</td>
        <td>String</td>
        <td>Get/Set the customer/supplier account address 's first line.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>AccountAddress2</td>
        <td>String</td>
        <td>Get/Set the customer/supplier account address 's second line.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>AccountID</td>
        <td>Int32</td>
        <td>Get/Set the unique identifier of the customer/supplier.
        </td>
        <td>
            <ul>
                <li>Cannot be negative or 0.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>AccountName</td>
        <td>String</td>
        <td>Get/Set the customer/supplier account name. It is duplicated here from the customer/supplier account record
            as it may have changed since the order was created.
        </td>
        <td>
            <ul>
                <li>Cannot be be null or empty.</li>
                <li>Cannot be more than 50 characters.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>AccountTaxCode</td>
        <td>String</td>
        <td>Get/Set the account tax code if the customer/supplier uses a default tax code. This field is used only if
            the UseAccountTaxCode flag is set.
        <td>
            <ul>
                <li>Cannot be more than 50 characters.</li>
            </ul>
        </td>
    </tr>
    </td>
    <tr>
        <td>ApprovalStatusName</td>
        <td>String</td>
        <td>Get the approval status name. Value is no approval if there is none.
        </td>
        <td>
            <ul>
                <li></li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>AreaID</td>
        <td>String</td>
        <td>Get/Set the area unique identifier related to the order.
        </td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>AuthorUserID</td>
        <td>String</td>
        <td>Get the unique identifier of the user who created the order.
        </td>
        <td>
            <ul>
                <li>Cannot be null</li>
                <li>Cannot be empty</li>
                <li>Cannot be more than 8 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>AuthorUserName</td>
        <td>String</td>
        <td>Get the name of the user who created the order.
        </td>
        <td>
            <ul>
                <li>Cannot be null</li>
                <li>Cannot be empty</li>
                <li>Cannot be more than 8 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>City</td>
        <td>String</td>
        <td>Get/Set customer/supplier city.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Contact</td>
        <td>String</td>
        <td>Get/Set the customer/supplier contact name.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Country</td>
        <td>String</td>
        <td>Get/Set the customer/supplier country's name.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>County_State</td>
        <td>String</td>
        <td>Get/Set the customer/supplier county or state.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>CreationDate</td>
        <td>DateTime</td>
        <td>Get the order creation date.</td>
        <td>
            <ul>
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>CurrencyCode</td>
        <td>String</td>
        <td>Get/Set the currency code of the order.</td>
        <td>
            <ul>
                <li>Cannot be null</li>
                <li>Cannot be empty</li>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>DeliveryAddress1</td>
        <td>String</td>
        <td>Get/Set customer/supplier delivery address's first line.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>DeliveryAddress2</td>
        <td>String</td>
        <td>Get/Set customer/supplier delivery address's second line.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>DeliveryAccountName</td>
        <td>String</td>
        <td>Get/Set customer/supplier delivery account name. The delivery account name can be different from the account
            name.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>DeliveryCity</td>
        <td>String</td>
        <td>Get/Set the customer/supplier delivery city.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>DeliveryCounty_State</td>
        <td>String</td>
        <td>Get/Set customer/supplier delivery county or state.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>DeliveryCountry</td>
        <td>String</td>
        <td>Get/Set the customer/supplier delivery country.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>DeliveryDate</td>
        <td>DateTime</td>
        <td>Get/Set the order delivery date.</td>
        <td>
            <ul></ul>
        </td>
    </tr>
    <tr>
        <td>DeliveryPostCode</td>
        <td>String</td>
        <td>Get/Set the customer/supplier delivery post code.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>DepartmentID</td>
        <td>String</td>
        <td>Get/Set the default department ID.</td>
        <td>
            <ul>
                <li>Cannot be null</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>DiscountRate</td>
        <td>Decimal</td>
        <td>Get/Set the default discount rate for the order.</td>
        <td>
            <ul>
                <li>Cannot be negative</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>ExchangeRate</td>
        <td>Decimal</td>
        <td>Get/Set the currency exchange rate between the customer/supplier currency and the system base currency for
            the current order.</td>
        <td>
            <ul>
                <li>Cannot be negative or 0</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>ExternalApproverName</td>
        <td>String</td>
        <td>Get the name of the approver.</td>
        <td>
            <ul>
                <li>Cannot be null</li>
                <li>Cannot be empty</li>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>ExternalReference</td>
        <td>String</td>
        <td>Get/Set the order external reference.</td>
        <td>
            <ul>
                <li>Cannot be null</li>
                <li>Cannot be empty</li>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>ForCollection</td>
        <td>Boolean</td>
        <td>Get/Set a flag indicating whether the order is for collection or not.</td>
        <td>
            <ul></ul>
        </td>
    </tr>
    <tr>
        <td>Hold</td>
        <td>Int16</td>
        <td>Get/Set the hold status of the invoice. Unknown List Class</td>
        <td>
            <ul></ul>
        </td>
    </tr>
    <tr>
        <td>IsClosed</td>
        <td>Boolean</td>
        <td>Get whether the order has been closed or not.</td>
        <td>
            <ul></ul>
        </td>
    </tr>
    <tr>
        <td>Ledger</td>
        <td>LedgerType</td>
        <td>Get the order ledger type: Sales or Purchases.</td>
        <td>
            <ul></ul>
        </td>
    </tr>
    <tr>
        <td>Lines</td>
        <td>OrderLine[]</td>
        <td>Get the array of lines of the order. There is not limit to the amount of lines an order can have.</td>
        <td>
            <ul></ul>
        </td>
    </tr>
    <tr>
        <td>Notes</td>
        <td>String</td>
        <td>Get/Set some notes on the order.</td>
        <td>
            <ul>
                <li>Cannot be more than 250 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>OrderID</td>
        <td>Int32</td>
        <td>Get the Order unique identifier.</td>
        <td>
            <ul>
                <li>Cannot be negative or 0.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>OrderNumber</td>
        <td>String</td>
        <td>Get/Set the order number. Used only if the customer/supplier does not use auto-numbering for orders.</td>
        <td>
            <ul>
                <li>Cannot be null</li>
                <li>Cannot be empty</li>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>PaymentMethodID</td>
        <td>String</td>
        <td>Get/Set the customer/supplier payment method.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Phone</td>
        <td>String</td>
        <td>Get/Set the customer/supplier phone number.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>PostCode</td>
        <td>String</td>
        <td>Get/Set customer/supplier post code.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>QuoteID</td>
        <td>Nullable <br> Int 32</td>
        <td>Get the quote unique identifier if the order has been created by promoting a quote. </td>
        <td>
            <ul></ul>
        </td>
    </tr>
    <tr>
        <td>QuoteNumber</td>
        <td>String</td>
        <td>Get the quote number if the order has been created by promoting a quote.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>ShipmentViaID</td>
        <td>String</td>
        <td>Get/Set the ship via unique identifier.</td>
        <td>
            <ul>
                <li>Cannot be more than 50 characters long</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Status</td>
        <td>OrderStatus</td>
        <td>Get the order status: <br><br>
            <li>Reserved: the order has just been created and has not been delivered yet. The stock quantities have been
                reserved on the corresponding items.<br><br>
            <li>PartiallyDelivered: the order has been partially delivered, some of it is still outstanding
                though.<br><br>
            <li>FullyDelivered: all stock has been delivered<br><br>
            <li>Complete: all deliveries have been invoiced<br><br>
            <li>Closed: the order was closed before reaching completion date.
        </td>
        <td>
            <ul>
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>TransferID</td>
        <td>Int32</td>
        <td>Get the franchisor's Sales Quote ID if the purchase order was transferred as a quote from a franchisee to a
            franchisor.</td>
        <td>
            <ul></ul>
        </td>
    </tr>
    <tr>
        <td>TransferReference</td>
        <td>String</td>
        <td>Get the transfer reference if the purchase order was transferred as a quote from a franchisee to a
            franchisor.</td>
        <td>
            <ul></ul>
        </td>
    </tr>
    <tr>
        <td>UseAccountTaxCode</td>
        <td>Boolean</td>
        <td>Get/Set a flag indicating whether the customer/supplier chooses to use the tax code from itself rather than
            the ones coming from the stock items. This is only useful for interactive use, on the web service this does
            not do anything.</td>
        <td>
            <ul>
                <li>Cannot be null</li>
            </ul>
        </td>
    </tr>
</table>