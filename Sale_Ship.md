You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###ship

Use to mark a sale as shipped. (This will settle an auth-only sale)

####Arguments

* _object_ - Object containing lineitem parameters.  _Parameters_ -> [**API Mark Shipped**](https://www.2checkout.com/documentation/api/sales/mark-shipped/)
* _callback_ - Function to be called on success/error

####Returns

Result Object

####Example Usage:

```js
args = {
    sale_id: "4774380224",
    tracking_number: "test"
};

tco.sales.ship(args, function (error, data) {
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
    "response_message": "Sale marked shipped."
}
```
