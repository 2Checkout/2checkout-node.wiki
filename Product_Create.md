You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###create

Use to create a product.

####Arguments

* _object_ - Object containing product parameters.  _Parameters_ -> [**API Create Product**](https://www.2checkout.com/documentation/api/products/create-product/)
* _callback_ - Function to be called on success/error

####Returns

Response Object

####Example Usage:

```js
args = {
    name: "test product",
    price: "0.01"
};

tco.products.create(args, function (error, data) {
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
    "assigned_product_id": "2560",
    "product_id": "4688359093",
    "response_code": "OK",
    "response_message": "Product successfully created"
}
```