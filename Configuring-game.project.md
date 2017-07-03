The **configuration phase** happens **before initialization** is called. The available configuration options are listed here.
- build
- available (allowed) custom dimensions
- available (allowed) resource currencies
- available (allowed) resource item types


**Build**

Build is used to specify the current version of your game. Recommended to use a 3 digit version like [major].[minor].[patch]. Add this to your **game.project** file (open it as a text file and add new section if necessary), notice there is a different entry for each platform:
```
[gameanalytics]
build_ios = 0.1
build_android = 0.1
build_html5 = 0.1
build_osx = 0.1
```


**User id**

The SDK will use device identifiers when possible on mobile platforms (iOS and Android) or else automatically generate a user id and this is perfectly fine for almost all cases. Sometimes it is useful to supply this user_id manually - for example if you download raw data for processing and need to match your internal user id (could be a database index on your user table) to the data collected through GameAnalytics. 


Note that if you introduce this into a game that is already deployed (using the automatic id) it will start counting existing users as **new users** and your metrics will be affected. Use this from the start of the app lifetime. 

``` lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.configureUserId( "my_custom_id" )
```

**Specifying allowed values**

For certain types it is required to define a whitelist containing possible unique values during the configuration phase. When the SDK is being used (after initialization) **only the specified values** will be allowed. **20** values are allowed for each list.


> :information_source:
> Processing many unique dimension values can be taxing for our servers. A few games with a poor implementation can seriously increase our cost and affect stability. Games will be blocked if they submit too many unique dimension values. We have this configuration requirement to guide users into planning what dimension values can be used.


``` lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.configureAvailableResourceCurrencies({"gems", "gold"});
gameanalytics.configureAvailableResourceItemTypes({"boost", "lives"});

gameanalytics.configureAvailableCustomDimensions01({"ninja", "samurai"});
gameanalytics.configureAvailableCustomDimensions02({"whale", "dolphin"});
gameanalytics.configureAvailableCustomDimensions03({"horde", "alliance"});
```

>:information_source:  
> Each **resource currency** string should only contain [A-Za-z] characters.  

&nbsp;

[**NEXT &nbsp;→**](Initializing)