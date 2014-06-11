You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###create

Use to create a coupon.

####Arguments

* _object_ - Object containing coupon parameters.  _Parameters_ -> [**API Create Coupon**](https://www.2checkout.com/documentation/api/products/create-coupon/)
* _callback_ - Function to be called on success/error

####Returns

Returns an Array or JSON object depending on your specification.

####Example Usage:

```js
args = {
    date_expire: "2099-01-01",
    type: "sale",
    value_off: "0.01",
    minimum_purchase: "0.03"
};

tco.coupons.create(args, function (error, data) {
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
    "coupon_code": "APITEST004",
    "response_code": "OK",
    "response_message": "Coupon successfully created"
}
```