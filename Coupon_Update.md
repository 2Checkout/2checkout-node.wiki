You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###update

Use to update an existing coupon.

####Arguments

* _object_ - Object containing coupon parameters.  _Parameters_ -> [**API Update Coupon**](https://www.2checkout.com/documentation/api/products/update-coupon/)
* _callback_ - Function to be called on success/error

####Returns

Response Object

####Example Usage:

```js
args = {
    coupon_code: "APIMODIFY002",
    value_off: "0.02",
    minimum_purchase: "0.03"
};

tco.coupons.update(args, function (error, data) {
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
    "coupon_code": "APIMODIFY002",
    "response_code": "OK",
    "response_message": "Coupon updated successfully"
}
```