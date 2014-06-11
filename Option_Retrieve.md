You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###retrieve

Use to retrieve a product option.

####Arguments

* _object_ - Object containing option parameters.  _Parameters_ -> [**API Detail Option**](https://www.2checkout.com/documentation/api/products/detail-option/)
* _callback_ - Function to be called on success/error

####Returns

Single Product Option Object.

####Example Usage:

```js
args = {
    option_id: 4635212971
};

tco.productOptions.retrieve(args, function (error, data) {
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
    "option": [
        {
            "option_id": "4688355343",
            "option_name": "decibels",
            "option_values": [
                {
                    "option_value_id": "4688355346",
                    "option_value_name": "150dB",
                    "option_value_surcharge": "11.00"
                },
                {
                    "option_value_id": "4688441332",
                    "option_value_name": "200dB",
                    "option_value_surcharge": "22.00"
                },
                {
                    "option_value_id": "4688441335",
                    "option_value_name": "250dB",
                    "option_value_surcharge": "33.00"
                }
            ]
        }
    ],
    "response_code": "OK",
    "response_message": "Option detail retrieved successfully."
}
```