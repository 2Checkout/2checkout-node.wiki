You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###delete

Use to delete an existing product.

####Arguments

* _object_ - Object containing product parameters.  _Parameters_ -> [**API Delete Product**](https://www.2checkout.com/documentation/api/products/delete-product/)
* _callback_ - Function to be called on success/error

####Returns

Response Object

####Example Usage:

```js
args = {
    product_id: 4691409938
};

tco.products.delete(args, function (error, data) {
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
    "response_message": "Product successfully deleted."
}
```