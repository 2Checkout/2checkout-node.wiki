2Checkout returns both the buyer and a set of sale parameters including any custom parameters to the approved URL when the sale has been completed. This method provides a binding to validate the MD5 hash.

##Methods

##check

Use to validate the MD5 hash.

####Arguments

* _array_ __Parameters__
 * An array of the returned parameters.
* _string_ __secret word__
 * Secret Word used to validate MD5 hash _(Set on Site Management page)_

####Returns

Returns the result of the hash check.

####Example Usage:

```php
$params = array();
foreach ($_REQUEST as $k => $v) {
    $params[$k] = $v;
}

$passback = Twocheckout_Return::check($params, "tango");
```

####Example Response:

```php
Array
(
    [response_code] => Success
    [response_message] => Hash Matched
)
```
