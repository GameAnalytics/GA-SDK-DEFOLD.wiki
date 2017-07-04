### Overview

Add new business event. Can first be called after [gameanalytics.initialize()](gameanalytics.initialize()) is called.

### Syntax

	gameanalytics.addBusinessEvent( options )

#### options <sup>(required)</sup>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ Required parameters: 
* **currency** ([String](http://docs.coronalabs.com/api/type/String.html)): currency code in ISO 4217 format, e.g USD
* **itemType** ([String](http://docs.coronalabs.com/api/type/String.html)): the type / category of the item
* **itemId** ([String](http://docs.coronalabs.com/api/type/String.html)): specific item bought 

Optional parameters (for both Android iOS):
* **cartType** ([String](http://docs.coronalabs.com/api/type/String.html)): the game location of the purchase
* **amount** ([Number](http://docs.coronalabs.com/api/type/Number.html)): amount in **cents** 
* **receipt** ([String](http://docs.coronalabs.com/api/type/String.html)):
  * Android:
    * Android IAP receipt, must be a string not encoded to base64 as the Android library will handle the encoding 
    * signature also required when used, read more [here](https://developer.android.com/google/play/billing/billing_reference.html#getBuyIntent)
  * iOS:
    * App Store receipt, must be base64 string, read more [here](https://developer.apple.com/library/content/releasenotes/General/ValidateAppStoreReceipt/Chapters/ValidateRemotely.html)

### Android receipt json schema

```
{
    "orderId": "<order_id>",
    "packageName": "<package_name>",
    "productId": "<product_id>",
    "purchaseTime": 1484080095335,
    "purchaseState": 0,
    "purchaseToken": "<purchase_token>"
}
```

Optional parameters (for Android):
* **signature** (String): Android IAP signature, must be base64 string, required when using **receipt** read more [here](https://developer.android.com/google/play/billing/billing_reference.html#getBuyIntent)

Optional parameters (for iOS): 
* **autoFetchReceipt** ([Boolean](http://docs.coronalabs.com/api/type/Boolean.html)): if true auto-fetch receipt


## Examples

``````lua
-- Non-validated business event (all platforms)
gameanalytics.addBusinessEvent {
    currency = "USD",
    amount = 100,
    itemType = "boost",
    itemId = "megaBoost",
    cartType = "shop"
}

local info = sys.get_sys_info()

-- Validated business event (for Android)
if(info.system_name == "Android") then
    gameanalytics.addBusinessEvent {
        currency = "USD",
        amount = 100,
        itemType = "boost",
        itemId = "megaBoost",
        cartType = "shop",
        receipt = "<your_iap_receipt_goes_here>",
        signature = "<your_iap_signature_goes_here>"
   }
end

-- Validated business event (for iOS)
if(info.system_name == "iPhone OS") then
    gameanalytics.addBusinessEvent {
        currency = "USD",
        amount = 100,
        itemType = "boost",
        itemId = "megaBoost",
        cartType = "shop",
        receipt = "<your_iap_receipt_goes_here>"
    }

    -- Validated business event using auto-fetch receipt (for iOS)
    gameanalytics.addBusinessEvent {
        currency = "USD",
        amount = 100,
        itemType = "boost",
        itemId = "megaBoost",
        cartType = "shop",
        autoFetchReceipt = true
    }
end
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.addResourceEvent())