The **game.project** file must configured before using the SDK. The available configuration options are listed here.
- Game Key + Secret Key
- Build (optional)
- Custom dimensions (optional)
- Resource Currency and Item Types (optional)
- Use custom user id (optional)
- Use manual session handling (optional)
- Logging

Remember to create new section for the SDK in the game.project file:

```
[gameanalytics]
```

#### Game Key + Secret Key
For each platform you need to configure a set of game keys.
> :information_source:  
> **game key** is a unique identifier for your game.  
> **secret key** is used to protect event data from being tampered with as it travels to the GameAnalytics servers. 

Notice there is a specific entry for each platform:
```
[gameanalytics]
game_key_ios = IOS_GAME_KEY
secret_key_ios = IOS_SECRET_KEY
game_key_android = ANDROID_GAME_KEY
secret_key_android = ANDROID_SECRET_KEY
game_key_html5 = HTML5_GAME_KEY
secret_key_html5 = HTML5_SECRET_KEY
game_key_osx = OSX_GAME_KEY
secret_key_osx = OSX_SECRET_KEY
```

#### Build
Build is used to specify the current version of your game. Recommended to use a 3 digit version like [major].[minor].[patch]. Notice there is a specific entry for each platform:
```
[gameanalytics]
build_ios = 0.1
build_android = 0.1
build_html5 = 0.1
build_osx = 0.1
```

#### Custom Dimensions
During gameplay it is possible to set values for 3 different custom dimensions. For each **custom dimension** it is needed specify a whitelist. You cannot set a **custom dimension** value unless it is specified here first.

> :information_source:  
> For more information about **custom dimensions** go [here](http://www.gameanalytics.com/docs/custom-dimensions).

The dimensions are comma-seperated like shown in the example (remember no space in between each entry):
```
[gameanalytics]
custom_dimensions_01 = ninja,samurai
custom_dimensions_02 = whale,dolphin
custom_dimensions_03 = horde,alliance
```

#### Resource Currency and Item Types
When submitting resource events you specify a **resource currency** and **resource item type**. It is needed to specify a whitelist for each of these. You cannot submit a resource event using other values than specified here.
 
>:information_source:  
> Each **resource currency** string should only contain [A-Za-z] characters.

The currencies and item types are comma-seperated like shown in the example (remember no space in between each entry):

```
[gameanalytics]
resource_currencies = gold,gems
resource_item_types = boost,lives
```

#### Use custom id
The SDK will use device identifiers when possible on mobile platforms (iOS and Android) or else automatically generate a user id and this is perfectly fine for almost all cases. Sometimes it is useful to supply this user_id manually - for example if you download raw data for processing and need to match your internal user id (could be a database index on your user table) to the data collected through GameAnalytics. 

Note that if you introduce this into a game that is already deployed (using the automatic id) it will start counting existing users as **new users** and your metrics will be affected. Use this from the start of the app lifetime.

> :information_source:  
> When using custom id you need to remember GameAnalytics will first be fully initialized when you have set the custom id. No events can be sent before GameAnalytics is fully initialized. 

To enable custom user id, add this to the game.project file:

```
[gameanalytics]
use_custom_id = 1
```

To set custom user id in the game call this from your script:

``` lua
gameanalytics.configureUserId( "my_custom_id" )
```

#### Use manual session handling
To enable manual session handling, add this to the game.project file:

```
[gameanalytics]
use_manual_session_handling = 1
```

To manual enable or disable session handling later on call this:

``` lua
gameanalytics.setEnabledManualSessionHandling(true)
```

Read more about sessions [here](Session-Handling) including **manual session handling**.

#### Loggging
The **info log** will output basic information about what is happening when your game is built for native. The **verbose log** will output the event JSON data that is being sent to the GameAnalytics servers when your game is built for native.

To enable them add this to the game.project file:

```
[gameanalytics]
enable_info_log = 1
enable_verbose_log = 1
```

&nbsp;

[**NEXT &nbsp;→**](Setup-for-HTML5)