You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###create

Use to create an option.

####Arguments

* _object_ - Object containing option parameters.  _Parameters_ -> [**API Create Option**](https://www.2checkout.com/documentation/api/products/create-option/)
* _callback_ - Function to be called on success/error

####Returns

Returns an Array or JSON depending on your format specification.

####Example Usage:

```js
args = {
    option_name: "test option",
    option_value_name: "value name",
    option_value_surcharge: "0.01"
};

tco.productOptions.create(args, function (error, data) {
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
    "option_id": "1234567890",
    "response_code": "OK",
    "response_message": "Option created successfully"
}
```