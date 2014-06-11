You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###reauth

Use to reauthorize a sale.

####Arguments

* _object_ - Object containing lineitem parameters.  _Parameters_ -> [**API Reauth**](https://www.2checkout.com/documentation/api/sales/reauth/)
* _callback_ - Function to be called on success/error

####Returns

Result Object

####Example Usage:

```js
args = {
    sale_id: "4774380224"
};

tco.sales.reauth(args, function (error, data) {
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
    "response_message": "Payment reauthorized."
}
```