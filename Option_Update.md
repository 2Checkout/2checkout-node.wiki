You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###update

Use to update a product option.

####Arguments

* _object_ - Object containing option parameters.  _Parameters_ -> [**API Update Option**](https://www.2checkout.com/documentation/api/products/update-option/)
* _callback_ - Function to be called on success/error

####Returns

Response Object

####Example Usage:

```js
args = {
    option_name: "test option",
    option_value_name: "value name",
    option_value_surcharge: "0.01"
};

tco.productOptions.update(args, function (error, data) {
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
    "response_message": "Option updated successfully"
}
```