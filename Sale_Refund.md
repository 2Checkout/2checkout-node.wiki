You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###refund

Use to issue a refund on a sale, invoice or lineitem.

####Arguments


* _object_ - Object containing refund invoice or refund lineitem parameters. _Parameters_ -> [**API Refund Invoice**](https://www.2checkout.com/documentation/api/sales/refund-invoice/) || [**API Refund Lineitem**](https://www.2checkout.com/documentation/api/sales/refund-lineitem/)
* _callback_ - Function to be called on success/error

####Returns

Result Object

####Example Usage:

```js
args = {
    sale_id: "4774380224",
    comment: "test",
    category: "5"
};

tco.sales.refund(args, function (error, data) {
    if (error) {
        console.log(error);
    } else {
        console.log(data.response_code);
    }
});
```

####Example Response:

```js
{
    "response_code": "OK",
    "response_message": "refund added to invoice"
}
```
