You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.
##Method

###update

Use to update an existing product.

####Arguments

* _object_ - Object containing product parameters.  _Parameters_ -> [**API Update Product**](https://www.2checkout.com/documentation/api/products/update-product/)
* _callback_ - Function to be called on success/error

####Returns

Response Object

####Example Usage:

```js
args = {
    name: "test product",
    price: "0.01"
};

tco.products.update(args, function (error, data) {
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
    "assigned_product_id": "2561",
    "product_id": "4691409938",
    "response_code": "OK",
    "response_message": "Product successfully updated"
}
```