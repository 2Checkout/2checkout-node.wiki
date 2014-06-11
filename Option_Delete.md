You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###delete

Use to delete a product option.

####Arguments

* _object_ - Object containing option parameters.  _Parameters_ -> [**API Delete Option**](https://www.2checkout.com/documentation/api/products/delete-option/)
* _callback_ - Function to be called on success/error

####Returns

Response Object

####Example Usage:

```js
args = {
    option_id: 4691409938
};

tco.productOptions.delete(args, function (error, data) {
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
    "response_message": "Option deleted successfully"
}
```