You must specify your API username and password when creating your 2checkout-node object (named ‘tco’ in these examples) before calling this method.

##Method

###stop

Use to stop a recurring lineitem.

####Arguments

* _object_ - Object containing lineitem parameters.  _Parameters_ -> [**Stop Lineitem Recurring**](https://www.2checkout.com/documentation/api/sales/stop-lineitem-recurring/)
* _callback_ - Function to be called on success/error


####Returns

Result Object

####Example Usage:

```js
args = {
    lineitem_id: "4774380224"
};

tco.sales.stop(args, function (error, data) {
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
    "response_message": "Recurring billing stopped for lineitem"
}
```